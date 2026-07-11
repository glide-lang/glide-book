<!-- desc: Faça várias coisas acontecerem ao mesmo tempo com corrotinas M:N, canais e select. Sem async/await — Glide segue o caminho inspirado em Go. -->
# Concorrência

> [!learn]
> Como executar muitas coisas ao mesmo tempo em Glide. A diferença entre `spawn` (corrotinas) e `spawn_thread` (threads de SO). Canais para passar valores com segurança entre eles. O macro `select!` para aguardar o canal que disparar primeiro. Por que Glide escolheu o modelo do Go em vez do async/await do Python.

Se um programa espera uma leitura de rede, depois uma escrita em disco, depois outra leitura de rede — ele passa a maior parte do tempo *bloqueado no relógio de outra coisa*. A solução é fazer outro trabalho útil durante essas esperas. Há várias maneiras de fazer isso; Glide escolhe uma forma específica inspirada em Go.

## As duas maneiras que o Glide escalona trabalho

Você vai conhecer duas palavras-chave. Elas parecem quase idênticas, mas fazem coisas bem diferentes por baixo dos panos.

- **`spawn`** — inicia uma **corrotina** (também chamada de "go-routine" no Go). Barato: uma corrotina custa ~192 bytes de memória em Glide. O runtime consegue escalonar milhões delas em apenas algumas threads de SO (é isso que "M:N" significa — M corrotinas em N threads). Use para a maioria das situações.
- **`spawn_thread`** — inicia uma **thread de SO** de verdade. Caro (~1 MB de pilha cada), mas cada uma é verdadeiramente independente. Use quando precisar chamar algo que *bloqueia uma thread de SO* (uma biblioteca C síncrona, uma syscall bloqueante que o runtime não consegue interceptar).

No dia a dia com Glide, **você vai usar `spawn` quase exclusivamente.**

```glide
fn worker(id: i32) {
    println!("worker", id, "starting");
    // ... faz alguma coisa
    println!("worker", id, "done");
}

fn main() -> i32 {
    spawn worker(1);
    spawn worker(2);
    spawn worker(3);
    // espera por elas de alguma forma — veja canais e WaitGroup abaixo
    return 0;
}
```

> [!note] Por que não usar async/await como no Python?
> Python e JavaScript impõem o problema da *coloração de funções*: um `async def` só pode ser aguardado por outro `async def`. Isso divide a linguagem em duas. As corrotinas do Glide são invisíveis no ponto de chamada — qualquer função pode ser executada com `spawn`, e dentro de uma corrotina você chama funções normais normalmente. O runtime suspende a corrotina em I/O bloqueante sem mudar a sintaxe.

## Canais: como as corrotinas se comunicam

As corrotinas não compartilham variáveis por padrão — elas se comunicam através de **canais**. Um canal é um pipe tipado: em uma extremidade você envia com `.send(value)`, e na outra recebe com `.recv()`.

```glide
fn producer(c: chan<i32>) {
    for i in 0..5 {
        c.send(i * i);
    }
    c.close();
}

fn main() -> i32 {
    let c: chan<i32> = make_chan(2);     // com buffer: comporta até 2 valores pendentes
    spawn producer(c);

    while let v = c.recv() {              // drena o canal até ele ser fechado
        println!("got:", v);
    }
    return 0;
}
```

O que está acontecendo:
- `make_chan(2)` cria um canal com buffer capaz de armazenar 2 valores antes de `send` bloquear.
- `c.send(i * i)` bloqueia se o buffer estiver cheio.
- `c.recv()` bloqueia se o buffer estiver vazio e retorna o valor diretamente — um `T`, não um wrapper. Em um canal *fechado e drenado*, retorna um `T` com valor zero.
- `while let v = c.recv() { ... }` é o idioma para "drenar até fechar": extrai valores e para limpo quando o canal é fechado e vazio. (Não existe a palavra-chave `loop` em Glide — use `while let` aqui, ou `while true { ... }` para um loop incondicional.)
- `c.close()` sinaliza que "não vêm mais valores".

> [!tip] Canais substituem locks
> Em Python ou Java você protegeria estado compartilhado com um `Lock`. Em Glide, geralmente você não compartilha — passa valores por canais. *"Não se comunique compartilhando memória; compartilhe memória se comunicando."* (A frase do Go encaixa perfeitamente.)

### Canais sem buffer

Passe `0` para `make_chan` para ter um canal **síncrono** — emissor e receptor precisam se encontrar no mesmo ponto no tempo. Útil para handshakes:

```glide
let ready: chan<i32> = make_chan(0);
spawn function_that_signals_when_ready(ready);
ready.recv();          // bloqueia até que a corrotina filha envie algo
println!("the worker said it's ready");
```

## `select!`: aguardando múltiplos canais

Quando uma corrotina quer esperar por *qualquer* um de vários eventos que disparar primeiro, use `select!`. Mesma forma que o `select` do Go ou o `receive` do Erlang.

```glide
import stdlib::time::*;

fn main() -> i32 {
    let a: chan<string> = make_chan(0);
    let b: chan<string> = make_chan(0);
    let timeout: chan<i64> = after(Duration::from_millis(2000));   // dispara após 2s

    spawn slow_query(a);
    spawn slow_query(b);

    select! {
        msg = a.recv() => { println!("a said:", msg); }
        msg = b.recv() => { println!("b said:", msg); }
        _   = timeout.recv() => { println!("timed out"); }
    }
    return 0;
}
```

Cada braço tem a forma `binding = chan.recv() => { ... }`. O `recv()` entrega o valor diretamente, então você usa `msg` (não `msg.val`) dentro do braço; use `_` quando só importa que o canal disparou. O primeiro braço cujo canal estiver pronto vence; os demais são abandonados. Se vários estiverem prontos ao mesmo tempo, `select!` escolhe um (atualmente na ordem dos braços; versões futuras podem aleatorizar).

> [!tip] `select!` + um canal de timeout é o deadline idiomático
> `after(d: Duration)` (de `stdlib::time`) retorna um `chan<i64>` que dispara uma vez após o delay. Combiná-lo com `select!` é como você dá um limite de tempo a uma consulta sem escrever um timer na mão.

## Um pool de workers

Juntando tudo: inicie N corrotinas worker, alimente-as com jobs por um canal e colete os resultados por outro canal. Padrão clássico, ~25 linhas:

```glide title="workers.glide"
fn worker(id: i32, jobs: chan<i32>, results: chan<i32>) {
    while let j = jobs.recv() {            // drena até jobs ser fechado
        results.send(j * 2);               // finge que o trabalho é `value * 2`
    }
    println!("worker", id, "exiting");
}

fn main() -> i32 {
    let jobs:    chan<i32> = make_chan(10);
    let results: chan<i32> = make_chan(10);

    for w in 1..=3 { spawn worker(w, jobs, results); }

    // enfileira 8 jobs
    for j in 1..=8 { jobs.send(j); }
    jobs.close();

    // coleta 8 resultados
    for _ in 0..8 {
        let r: i32 = results.recv();
        println!("result:", r);
    }
    return 0;
}
```

Três workers compartilham a fila. O primeiro que estiver livre pega o próximo job. Baseado em canais, sem memória compartilhada, sem locks.

## Aguardando o trabalho iniciado: `WaitGroup`

Canais permitem *coletar* resultados, mas às vezes você só precisa esperar até que um lote de corrotinas termine — sem valores a recolher. `stdlib::sync::WaitGroup` é um contador para exatamente isso: `add(n)` antes de iniciar, cada worker chama `done()` ao terminar, e o pai faz `wait()` até o contador chegar a zero.

```glide title="waitgroup.glide"
import stdlib::sync::*;

fn worker(id: i32, wg: *WaitGroup) {
    defer wg.done();               // decrementa em todo caminho de saída
    println!("worker", id, "done");
}

fn main() -> i32 {
    let wg: *WaitGroup = WaitGroup::new();
    defer wg.free();

    wg.add(3);                     // espera três chamadas a done()
    for w in 1..=3 { spawn worker(w, wg); }
    wg.wait();                     // bloqueia até os três terminarem

    println!("all workers finished");
    return 0;
}
```

Adicione a contagem total *antes* de iniciar — chamar `add` de dentro de um worker enquanto o pai já está em `wait()` é uma condição de corrida. `defer wg.done()` garante que o decremento ocorra em todo caminho de retorno.

## Quando você realmente precisa de estado compartilhado

Às vezes um dado genuinamente precisa ser acessado por várias corrotinas — um contador, um cache, um registro. Use `stdlib::sync::Mutex<T>`:

```glide
import stdlib::sync::*;

fn increment(m: *Mutex<i32>) {
    m.lock();
    m.set(m.get() + 1);   // lê + escreve o valor protegido
    m.unlock();
}

fn main() -> i32 {
    let m: *Mutex<i32> = Mutex::new(0);
    increment(m);
    increment(m);
    println!(m.get());    // 2
    return 0;
}
```

`m.lock()` bloqueia até o mutex estar livre; `m.get()` / `m.set(v)` leem e escrevem o valor protegido; `m.unlock()` o libera. Lock e unlock vêm em pares — todo `lock()` precisa de um `unlock()` correspondente em todo caminho de saída. Se preferir não controlar isso manualmente, `m.with(fn)` executa uma função enquanto mantém o lock e o libera ao terminar.

Para um simples inteiro compartilhado — um contador, uma flag — `stdlib::sync::Atomic` é mais leve que um mutex: `Atomic::new(0)`, e então as operações lock-free `.load()`, `.store(v)`, `.add(delta)` (retorna o valor *anterior*) e `.cas(expected, desired)` para compare-and-swap.

> [!mistake] Não recorra ao `Mutex` por reflexo
> Locks são a ferramenta certa às vezes, mas são fonte frequente de deadlocks e contenção. Prefira passar valores por canais; recorra ao `Mutex` só quando os dados genuinamente precisam ser compartilhados por referência.

## Quando usar `spawn_thread`

Se você estiver chamando algo que **bloqueia a thread de SO** — uma biblioteca C síncrona que não coopera com o runtime — você precisa de uma thread de SO real para não congelar o escalonador de corrotinas:

```glide
spawn_thread call_into_blocking_c_library();
```

No código Glide comum (I/O da biblioteca padrão, HTTP, canais, sleep), o runtime intercepta as chamadas bloqueantes e suspende a corrotina em vez da thread. Por isso você raramente precisa de `spawn_thread`.

## Um exemplo real: um pequeno servidor HTTP de eco

Juntando `spawn` + canais + I/O. Este é um servidor que funciona de verdade:

```glide title="echo_server.glide"
import stdlib::net::listener::*;
import stdlib::net::tcp::*;
import stdlib::bytes::*;

fn handle(c: *TcpStream) {
    defer c.close();
    let r: !*ByteBuffer = c.read(4096);
    if !r.is_ok() { return; }
    let buf: *ByteBuffer = r.unwrap();
    let _ = c.write_buf(buf);   // ecoa os bytes de volta diretamente
    buf.free();                 // ByteBuffer usa malloc — libere explicitamente
}

fn main() -> i32 {
    let r: !*TcpListener = TcpListener::bind(8080);
    if !r.is_ok() { return 1; }
    let l: *TcpListener = r.unwrap();
    defer l.close();
    println!("echo server on :8080");
    while true {
        let ac: !*TcpStream = l.accept();
        if !ac.is_ok() { continue; }
        spawn handle(ac.unwrap());     // cada conexão ganha sua própria corrotina
    }
    return 0;
}
```

Cada conexão recebida vira sua própria corrotina — o runtime consegue lidar com centenas de milhares delas de forma concorrente em apenas algumas threads de SO.

> [!try]
> Execute o trecho acima com `glide run`, depois `curl -X POST -d "hello" http://127.0.0.1:8080` em outro terminal. Você deve ver `hello` ecoado de volta.

## Onde ir a seguir

Você já sabe iniciar corrotinas, conectá-las com canais e encerrar com prazo definido usando `select!`. O último capítulo — [Módulos e pacotes](/book/09-modules-and-packages) — mostra como organizar múltiplos arquivos em um projeto e incorporar código externo.

> [!recap]
> `spawn` cria uma corrotina barata; `spawn_thread` cria uma thread de SO. Corrotinas se comunicam por **canais** (`make_chan(cap)`, `.send`, `.recv`, `.close`). `select!` aguarda o canal que disparar primeiro. `after(ms)` fornece um canal de timeout. `stdlib::sync::WaitGroup` espera um lote de corrotinas terminar; para estado genuinamente compartilhado, `stdlib::sync::Mutex<T>` (ou `Atomic` para um único inteiro). O modelo é inspirado no Go: concorrência barata, sem problema de coloração de funções, sem async/await.
