<!-- desc: Faça spawn e execute subprocessos com controle total sobre argv — capture stdout/stderr, defina variáveis de ambiente e diretório de trabalho, alimente stdin, transmita pipes em tempo real e inspecione códigos de saída e sinais. -->

# Processo

`stdlib::process` é uma API no estilo builder para fazer spawn de comandos externos com
controle total sobre argv: saída capturada, sobrescrita de variáveis de ambiente,
diretório de trabalho, stdin via pipe, códigos de saída e pipes de leitura/escrita em
tempo real. Internamente usa `fork`+`execvp` no POSIX e `CreateProcess` no Windows —
**não há shell intermediário**, ou seja, não há risco de quoting incorreto nem superfície
de ataque por injeção de shell.

## Import

```glide
import stdlib::process::*;
```

> [!note]
> Os exemplos desta página imprimem erros com `println!`. Os comentários de documentação
> no código-fonte usam `eprintln`, que vive em `stdlib::io` — adicione
> `import stdlib::io::*;` se quiser logging no stderr.

## Visão geral

O fluxo típico é: construir um `Command`, configurá-lo com métodos encadeados e depois
chamar `run()` (síncrono, bloqueia até o processo terminar) ou `spawn()` (não bloqueante,
retorna um `Child`).

```glide
let cmd: *Command = Command::new("git");
cmd.arg("rev-parse").arg("HEAD").capture_out();
let r: !ProcessResult = cmd.run();
if r.is_ok() {
    println!("HEAD = ${r.unwrap().stdout.trim()}");
}
cmd.free();
```

> [!note]
> `run()` e `spawn()` retornam `Err` **apenas quando o próprio spawn falha**
> (programa não encontrado, erro em `fork`/`CreateProcess`). Um programa que executa
> mas termina com código diferente de zero é um `ok(...)` bem-sucedido — verifique
> `ProcessResult.exit_code`.

### Superfície pública em resumo

| Item | Tipo | Resumo |
| --- | --- | --- |
| `ProcessResult` | struct | Resultado de uma execução concluída (código de saída, saída capturada, informações de sinal). |
| `Command` | struct + builder | Configura e inicia um subprocesso. |
| `Child` | struct | Handle para um processo em execução após spawn. |
| `ChildStdin` / `ChildStdout` / `ChildStderr` | struct | Handles de pipe em tempo real expostos após `spawn()`. |
| `Command::new` / `arg` / `args` / `env` / `env_clear` / `cwd` / `stdin_str` | fn builder | Configura programa, argumentos, variáveis de ambiente, diretório e stdin. |
| `Command::capture_out` / `capture_err` / `capture` | fn builder | Solicita captura de saída (consumida por `run()`). |
| `Command::pipe_stdin` / `pipe_stdout` / `pipe_stderr` | fn builder | Solicita pipes em tempo real (consumidos por `spawn()`). |
| `Command::run` | fn | Executa de forma síncrona; retorna `!ProcessResult`. |
| `Command::spawn` | fn | Inicia sem aguardar; retorna `!Child`. |
| `Command::free` | fn | Libera o builder. |
| `Child::wait` / `kill` | fn | Bloqueia aguardando saída / envia sinal ao filho. |
| `ChildStdin::write` / `close` | fn | Alimenta e fecha o stdin do processo filho. |
| `ChildStdout::read` / `read_all` / `close` | fn | Lê o stdout do processo filho. |
| `ChildStderr::read` / `read_all` / `close` | fn | Lê o stderr do processo filho. |
| `process_kill` | fn | Envia sinal a um PID arbitrário. |
| `process_exists` | fn | Verifica se um PID está vivo. |

## Tipos de resultado e configuração

### `ProcessResult`

O resultado de uma execução concluída. Retornado por `Command::run()` e `Child::wait()`.

```glide
pub struct ProcessResult {
    pub exit_code: i32,   // 0 = sucesso
    pub stdout: string,   // vazio se não capturado
    pub stderr: string,   // vazio se não capturado
    pub signaled: bool,   // true se o filho morreu por um sinal (POSIX)
    pub signal: i32,      // número do sinal; 0 se !signaled
}
```

| Campo | Tipo | Significado |
| --- | --- | --- |
| `exit_code` | `i32` | Status de saída do processo; `0` indica sucesso. No POSIX, morte por sinal é reportada como `128 + sinal`. |
| `stdout` | `string` | stdout capturado, ou `""` se nenhum flag de captura foi definido. |
| `stderr` | `string` | stderr capturado, ou `""` se nenhum flag de captura foi definido. |
| `signaled` | `bool` | `true` se o processo filho foi encerrado por um sinal (somente POSIX). |
| `signal` | `i32` | Número do sinal que encerrou o processo; `0` quando `signaled` é `false`. |

> [!tip]
> No POSIX, um processo filho encerrado pelo sinal `N` reporta `signaled == true`,
> `signal == N` **e** `exit_code == 128 + N` (convenção do shell). Verifique
> `signaled` primeiro se quiser distinguir os casos; use `exit_code` para a
> verificação portável "o comando teve sucesso?" (`exit_code == 0`).

### `Command`

O builder. Construído com `Command::new`, configurado com os métodos encadeados
abaixo e depois executado. Os campos são públicos, mas normalmente você só os acessa
por meio dos métodos.

```glide
pub struct Command {
    pub program: string,
    pub args: *Vector<string>,
    pub env_kv: *Vector<string>,   // entradas no formato "KEY=VAL"
    pub cwd_path: string,
    pub stdin_payload: string,
    pub flags: i32,                // bit 0 captura stdout, bit 1 captura stderr,
                                   // bit 2 env_clear, bit 3 pipe stdin,
                                   // bit 4 pipe stdout, bit 5 pipe stderr
}
```

### `Child`

Handle para um processo que foi iniciado via spawn e ainda está em execução. Os handles
de pipe são não-nulos apenas quando o builder `pipe_*` correspondente foi usado.

```glide
pub struct Child {
    pub pid: i32,
    pub stdin:  *ChildStdin,    // null a menos que pipe_stdin() tenha sido chamado
    pub stdout: *ChildStdout,   // null a menos que pipe_stdout() tenha sido chamado
    pub stderr: *ChildStderr,   // null a menos que pipe_stderr() tenha sido chamado
}
```

### Structs de handle de pipe

Cada uma envolve um único handle do sistema operacional (`HANDLE` no Windows, fd no POSIX).

```glide
pub struct ChildStdin  { pub handle: i64 }
pub struct ChildStdout { pub handle: i64 }
pub struct ChildStderr { pub handle: i64 }
```

## Construindo um comando

Todos os métodos do builder retornam `*Command`, o que permite encadeamento. `Command::new` aloca memória;
libere-a com `free()` (idealmente via `defer`).

### `new` / `free`

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `new` | `fn new(program: string) -> *Command` | Cria um builder para `program`. Argumentos, variáveis de ambiente, diretório de trabalho e stdin herdam os do processo pai por padrão; a saída é encaminhada ao pai, a menos que um método `capture_*` seja chamado. |
| `free` | `fn free(self: *Command)` | Libera o builder (seus vetores `args` e `env_kv` e a struct). Use com `defer`. |

```glide
let cmd: *Command = Command::new("echo");
defer cmd.free();
cmd.arg("hi").run();
```

> [!note]
> `Command::new` usa `malloc`, portanto o `*Command` retornado é um ponteiro **raw**
> que não é liberado automaticamente — você precisa chamar `free()` explicitamente.
> `free()` também libera os vetores internos `args` e `env_kv`; não os libere
> separadamente.

### Argumentos, variáveis de ambiente e diretório

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `arg` | `fn arg(self: *Command, a: string) -> *Command` | Adiciona um argumento posicional. |
| `args` | `fn args(self: *Command, vs: *Vector<string>) -> *Command` | Adiciona cada string de `vs` como argumento (copia as entradas; a posse de `vs` continua com você). |
| `env` | `fn env(self: *Command, key: string, value: string) -> *Command` | Define uma variável de ambiente para o processo filho (sobrescreve o ambiente herdado). Armazenada internamente como `"KEY=VAL"`. |
| `env_clear` | `fn env_clear(self: *Command) -> *Command` | Descarta o ambiente do processo pai; somente as variáveis definidas via `env(k,v)` chegam ao filho. |
| `cwd` | `fn cwd(self: *Command, path: string) -> *Command` | Define o diretório de trabalho do processo filho. |
| `stdin_str` | `fn stdin_str(self: *Command, s: string) -> *Command` | Envia `s` ao stdin do filho (somente com `run()`); o pipe é fechado após a escrita, sinalizando EOF. |

```glide
let extras: *Vector<string> = Vector::new();
extras.push_all!("--verbose", "input.txt");

let cmd: *Command = Command::new("tool");
cmd.arg("build")
   .args(extras)
   .env_clear()
   .env("PATH", "/usr/bin:/bin")   // somente PATH chega ao filho agora
   .cwd("/tmp/repo")
   .stdin_str("data\n")
   .capture();

let r: !ProcessResult = cmd.run();
if r.is_ok() { println!("exit: ${r.unwrap().exit_code}"); }
cmd.free();
```

> [!tip]
> `env_clear()` é independente de ordem — ela define um flag. A lógica de mesclagem
> sempre aplica as sobrescritas de `env(...)` por cima (ou no lugar, após um clear)
> do ambiente herdado. Portanto, `.env_clear().env("PATH", ...)` resulta em exatamente
> uma variável de ambiente.

> [!note]
> `args(vs)` copia cada string para o vetor `args` interno do comando — não assume a
> posse de `vs`. Você continua sendo o dono do vetor que passou; ele é liberado
> automaticamente ao final do seu escopo, então você não precisa liberá-lo manualmente.

### Captura de saída

Esses métodos definem flags de captura consumidos por `run()`. Sem nenhum deles, stdout e
stderr do processo filho herdam os do pai, e `ProcessResult.stdout`/`.stderr` serão `""`.

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `capture_out` | `fn capture_out(self: *Command) -> *Command` | Captura stdout em `ProcessResult.stdout` (define o bit 0 do flag). |
| `capture_err` | `fn capture_err(self: *Command) -> *Command` | Captura stderr em `ProcessResult.stderr` (define o bit 1 do flag). |
| `capture` | `fn capture(self: *Command) -> *Command` | Captura ambos (equivalente a `capture_out().capture_err()`; define os bits 0+1). |

```glide
let cmd: *Command = Command::new("wc");
cmd.arg("-l").stdin_str("a\nb\nc\n").capture_out().capture_err();
let r: !ProcessResult = cmd.run();
if r.is_ok() {
    let pr: ProcessResult = r.unwrap();
    if pr.exit_code == 0 {
        println!("lines: ${pr.stdout.trim()}");   // "3"
    } else {
        println!("failed: ${pr.stderr}");
    }
}
cmd.free();
```

Capturar apenas stderr é o idioma para "executar um compilador/linter e exibir seus
diagnósticos em caso de falha":

```glide
let cmd: *Command = Command::new("gcc");
cmd.arg("missing.c").capture_err();
let r: !ProcessResult = cmd.run();
if r.is_ok() {
    let pr: ProcessResult = r.unwrap();
    if pr.exit_code != 0 {
        println!("compile failed: ${pr.stderr.trim()}");
    } else {
        println!("ok");
    }
} else {
    println!("could not launch gcc: ${r.unwrap_err()}");
}
cmd.free();
```

> [!note]
> Quando stdout e stderr são capturados ao mesmo tempo, eles são drenados de forma
> concorrente (uma thread auxiliar lê stderr enquanto a thread principal lê stdout).
> Isso evita o deadlock clássico em que um buffer de pipe de ~64 KB fica cheio e o
> processo filho trava ao tentar escrever no outro stream.

### Solicitação de pipes em tempo real

Esses métodos definem flags respeitados apenas por `spawn()`. Após o `spawn()`, o handle
`Child.stdin` / `.stdout` / `.stderr` correspondente será não-nulo.

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `pipe_stdin` | `fn pipe_stdin(self: *Command) -> *Command` | Abre um pipe de stdin em tempo real (bit 3 do flag); use `child.stdin.write(s)` / `.close()`. |
| `pipe_stdout` | `fn pipe_stdout(self: *Command) -> *Command` | Abre um pipe de stdout em tempo real (bit 4 do flag); leia com `child.stdout.read(n)` / `.read_all()`. |
| `pipe_stderr` | `fn pipe_stderr(self: *Command) -> *Command` | Abre um pipe de stderr em tempo real (bit 5 do flag); leia com `child.stderr.read(n)` / `.read_all()`. |

## Execução

### `run`

```glide
pub fn run(self: *Command) -> !ProcessResult
```

Executa de forma síncrona e bloqueia até o processo filho terminar. Respeita `capture_*`,
`stdin_str`, `env`, `env_clear`, `cwd`. Retorna `Err` apenas em caso de falha no spawn;
uma saída com código diferente de zero ainda é `ok(...)`.

```glide
let r: !ProcessResult = Command::new("echo").arg("hi").capture_out().run();
if r.is_ok() {
    let pr: ProcessResult = r.unwrap();
    println!("exit: ${pr.exit_code}");
    println!("out:  ${pr.stdout.trim()}");   // "hi"
}
```

Como `run()` retorna `!ProcessResult`, você pode propagar falhas de spawn com `?` e
reservar `Err` para problemas genuínos de inicialização, mapeando uma saída com código
não-zero para seu próprio erro:

```glide
fn capture_uname() -> !string {
    let cmd: *Command = Command::new("uname");
    defer cmd.free();
    let r: ProcessResult = cmd.arg("-s").capture_out().run()?;
    if r.exit_code != 0 { return err("uname failed"); }
    return ok(r.stdout.trim());
}
```

### `spawn`

```glide
pub fn spawn(self: *Command) -> !Child
```

Inicia o processo sem aguardar e retorna um `Child`. stdin/stdout/stderr herdam os do
processo pai **a menos que** um método `pipe_*` tenha sido chamado. Os flags `capture_*`
e `stdin_str` são ignorados neste caminho — use os pipes em tempo real em seu lugar.

```glide
let r: !Child = Command::new("sleep").arg("60").spawn();
if r.is_ok() {
    let ch: Child = r.unwrap();
    println!("pid: ${ch.pid}");
    let k: ! = ch.kill(9);          // SIGKILL no POSIX, TerminateProcess no Windows
    if k.is_err() { println!(k.unwrap_err()); }
    let res: !ProcessResult = ch.wait();
    if res.is_ok() {
        let pr: ProcessResult = res.unwrap();
        if pr.signaled {
            println!("killed by signal ${pr.signal}");
        } else {
            println!("exited ${pr.exit_code}");
        }
    }
}
```

> [!note]
> Internamente, `spawn()` escolhe o caminho correto automaticamente: se nenhum flag
> `pipe_*` estiver definido, usa o spawn simples (stdio herdado); caso contrário, abre
> apenas os pipes solicitados e preenche os campos correspondentes em `Child`.

## Controlando um `Child`

### `wait` / `kill`

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `wait` | `fn wait(self: *Child) -> !ProcessResult` | Bloqueia até o processo filho terminar e coleta seu resultado. `stdout`/`stderr` são sempre vazios (spawn não captura). |
| `kill` | `fn kill(self: *Child, sig: i32) -> !` | Envia o sinal `sig`. POSIX: `kill(pid, sig)`. Windows: ignora `sig` e chama `TerminateProcess`. Retorna `Err` em caso de falha. |

```glide
let r: !Child = Command::new("true").spawn();
if r.is_ok() {
    let res: !ProcessResult = r.unwrap().wait();
    if res.is_ok() { println!("exited ${res.unwrap().exit_code}"); }
}
```

> [!note]
> `kill` retorna `!` (um `Result` simples sem valor). Verifique com `if k.is_err()`
> e leia `k.unwrap_err()` para a mensagem — um kill pode falhar se o PID não existir mais
> ou se você não tiver permissão.

> [!mistake]
> Sempre chame `wait()` (ou `kill()` seguido de `wait()`) em um processo filho com
> spawn. No POSIX, um processo filho que terminou mas não foi aguardado torna-se um
> zumbi, ocupando uma entrada na tabela de processos.

## Pipes em streaming

Quando `spawn()` é chamado após `pipe_stdin` / `pipe_stdout` / `pipe_stderr`, o
`Child` expõe handles de leitura/escrita em tempo real. Todos os métodos de
leitura/escrita/fechamento retornam um `Result` e expõem erros do sistema operacional
como `err("...")`.

### `ChildStdin`

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `write` | `fn write(self: *ChildStdin, s: string) -> !i32` | Escreve `s` no stdin do processo filho; retorna o número de bytes escritos. |
| `close` | `fn close(self: *ChildStdin) -> !` | Fecha o pipe (envia EOF). Idempotente — define o handle como `-1`. |

### `ChildStdout`

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `read` | `fn read(self: *ChildStdout, n: i32) -> !string` | Lê até `n` bytes; retorna `""` em EOF. |
| `read_all` | `fn read_all(self: *ChildStdout) -> !string` | Lê tudo até EOF. |
| `close` | `fn close(self: *ChildStdout) -> !` | Fecha o pipe de stdout. |

### `ChildStderr`

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `read` | `fn read(self: *ChildStderr, n: i32) -> !string` | Lê até `n` bytes; retorna `""` em EOF. |
| `read_all` | `fn read_all(self: *ChildStderr) -> !string` | Lê tudo que foi escrito no stderr até EOF. |
| `close` | `fn close(self: *ChildStderr) -> !` | Fecha o pipe de stderr. |

Um ciclo completo de ida e volta pelo `cat` — escreve a entrada, fecha stdin para EOF,
drena stdout e então chama `wait()`:

```glide
let cmd: *Command = Command::new("cat");
cmd.pipe_stdin().pipe_stdout();
let r: !Child = cmd.spawn();
if r.is_ok() {
    let ch: Child = r.unwrap();
    if ch.stdin != null {
        let w: !i32 = ch.stdin.write("hello\n");
        if w.is_ok() { println!("wrote ${w.unwrap()}"); }
        let c: ! = ch.stdin.close();        // EOF
        if c.is_err() { println!(c.unwrap_err()); }
    }
    if ch.stdout != null {
        let all: !string = ch.stdout.read_all();
        if all.is_ok() { print!(all.unwrap()); }
        let oc: ! = ch.stdout.close();
        if oc.is_err() { println!(oc.unwrap_err()); }
    }
    let done: !ProcessResult = ch.wait();
    if done.is_ok() { println!("exit ${done.unwrap().exit_code}"); }
}
cmd.free();
```

Para transmitir a saída em tempo real sem acumular tudo em buffer, faça um loop com
`read(n)` limitado e pare quando retornar uma string vazia (EOF):

```glide
let r: !Child = Command::new("ls").arg("-la").pipe_stdout().spawn();
if r.is_ok() {
    let ch: Child = r.unwrap();
    if ch.stdout != null {
        while true {
            let chunk: !string = ch.stdout.read(4096);
            if chunk.is_err() { println!(chunk.unwrap_err()); break; }
            if chunk.unwrap().len() == 0 { break; }   // EOF
            print!(chunk.unwrap());
        }
        let c: ! = ch.stdout.close();
        if c.is_err() { println!(c.unwrap_err()); }
    }
    let done: !ProcessResult = ch.wait();
    if done.is_ok() { println!("exit ${done.unwrap().exit_code}"); }
}
```

> [!note]
> Sempre verifique se `ch.stdin` / `ch.stdout` / `ch.stderr` são nulos antes de usá-los.
> Um handle é não-nulo apenas se o builder `pipe_*` correspondente foi chamado; ler de
> um pipe que você nunca solicitou desreferenciaria `null`.

> [!mistake]
> Quando você conecta stdin e stdout via pipe e o processo filho ecoa toda a entrada
> (como `cat`), escreva **toda** a entrada e `close()` o stdin *antes* de um
> `read_all()` bloqueante — caso contrário, o filho aguarda mais entrada enquanto você
> aguarda a saída. Para I/O intercalado, use chamadas limitadas de `read(n)` em vez de
> `read_all()`.

## Funções auxiliares no nível do módulo

Atuam diretamente sobre um PID, sem envolver `Command` ou `Child`.

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `process_kill` | `fn process_kill(pid: i32, sig: i32) -> !` | Envia o sinal `sig` ao `pid`. POSIX: `kill(pid, sig)`. Windows: `TerminateProcess` (`sig` é ignorado). Retorna `Err` em caso de falha. |
| `process_exists` | `fn process_exists(pid: i32) -> bool` | `true` se um processo ativo possui este PID. POSIX: `kill(pid, 0)`. Windows: `OpenProcess` + `GetExitCodeProcess(STILL_ACTIVE)`. |

```glide
if process_exists(1234) {
    let r: ! = process_kill(1234, 15);   // SIGTERM
    if r.is_err() { println!(r.unwrap_err()); }
} else {
    println!("pid 1234 not running");
}
```

> [!tip]
> `process_exists` retorna um `bool` simples, não um `Result` — ela não pode falhar,
> apenas responde "este PID está vivo agora?". Já `process_kill` é a que retorna `!`,
> portanto proteja-a com `if r.is_err()`.

## Advertências e notas de plataforma

- **Sem shell.** `Command::new("ls -la")` procura por um programa literalmente chamado
  `ls -la`. Passe o programa e cada argumento separadamente:
  `Command::new("ls").arg("-la")`. Para usar recursos do shell, invoque-o explicitamente:

  ```glide
  let cmd: *Command = Command::new("sh");
  cmd.arg("-c").arg("ls -la | wc -l").capture_out();
  let r: !ProcessResult = cmd.run();
  if r.is_ok() && r.unwrap().exit_code == 0 {
      println!("entries: ${r.unwrap().stdout.trim()}");
  }
  cmd.free();
  ```

- **Streaming e `run()` não se misturam.** `run()` ignora `pipe_*`; `spawn()` ignora
  `capture_*` e `stdin_str`. Escolha um modelo por comando.
- **Sinais são moldados pelo POSIX.** `signaled` / `signal` só têm significado no POSIX;
  no Windows, `kill` sempre força o encerramento independentemente do valor de `sig`.
- **Código de saída `127`** retornado por um `run()` que deu `ok` geralmente significa
  que o programa não foi encontrado ou que o `chdir` para o `cwd` falhou no filho
  (uma falha de `execvp` / `chdir` dentro do processo filho faz com que ele chame
  `_exit(127)`).
- **Libere o builder.** `Command::new` aloca com `malloc`; sempre chame `free()`
  (use `defer cmd.free();` logo após a construção) para liberar a struct e seus vetores
  internos.

## Veja também

- [`stdlib::os`](/book/21-os) — primitivas de nível mais baixo do sistema operacional (`os_shell` e afins).
- [`stdlib::env`](/book/22-env) — leitura e inspeção das variáveis de ambiente do processo pai.
- [`fs-io`](/book/20-fs-io) — `eprintln` e auxiliares de stream para registrar a saída capturada.
