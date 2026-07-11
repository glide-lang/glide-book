<!-- desc: Glide não tem exceções. Falhas vivem nos tipos de retorno: !T para "T ou um erro", ?T para "T ou nada". O operador ? transforma cinco linhas de tratamento de erros em uma. -->
# Erros como valores

> [!learn]
> Por que Glide não tem exceções. Os dois tipos que as substituem: `!T` (um valor ou um erro) e `?T` (um valor ou nada). O operador `?` que interrompe a execução automaticamente. O operador `??` para valores padrão. E `defer_err` para limpeza que só é acionada quando algo dá errado.

Em Python, uma função que falha *lança uma exceção* — um segundo caminho de retorno oculto que interrompe o fluxo normal até que algo a capture. Em Glide, **uma função que falha retorna um valor especial** que o chamador precisa examinar. Os modos de falha vivem na assinatura do tipo. Nada fica escondido.

Isso parece mais trabalhoso, e de início é — mas a recompensa é que você não consegue ignorar um erro por acidente, e todo lugar onde as coisas podem dar errado é **visível direto no código-fonte**.

## Os dois tipos em formato de falha

Existem dois tipos que codificam "a coisa pode não estar lá":

- **`!T`** — leia "bang T," significando "*um T, ou uma mensagem de erro*". Construído com `ok(value)` ou `err("message")`.
- **`?T`** — leia "maybe T," significando "*um T, ou nada*". Construído com `some(value)` ou `none()`.

Use `!T` quando algo **falhou por um motivo que vale explicar**. Use `?T` quando simplesmente **não há valor a retornar**, e você não precisa de um motivo.

```glide
fn parse_int(s: string) -> !i32 {
    if s.eq("") { return err("empty input"); }
    if !all_digits(s) { return err("not a number"); }
    return ok(/* o valor analisado */ 42);
}

fn first_vowel(s: string) -> ?string {
    for let i: i32 = 0; i < s.len(); i = i + 1 {
        if is_vowel(s.at(i).to_int()) {
            return some(s.substring(i, i + 1));
        }
    }
    return none();
}
```

> [!note] Por que dois tipos em vez de um?
> Muitas linguagens colapsam os dois em um único `Option` ou `Result`. Glide os mantém separados porque respondem a perguntas diferentes: `?T` é "está aqui?" e `!T` é "deu certo?". Misturá-los turva a intenção — você escreveria `Option<Result<T, E>>` em Rust e precisaria de uma frase inteira para explicar o que significa. O sistema de dois tipos torna a intenção óbvia à primeira vista.

## Lendo o valor de dentro

Você inspeciona os dois tipos por meio de **métodos**, não de campos. Dois fazem uma pergunta de sim/não; um entrega o payload.

Para `!T`:
- `.is_ok()` é `true` quando a operação teve sucesso, `.is_err()` quando falhou
- `.unwrap()` retorna o valor (**entra em pânico** se for o caso de erro)
- `.unwrap_err()` retorna a mensagem (entra em pânico se na verdade teve sucesso)

```glide
let r: !i32 = parse_int("42");
if r.is_ok() {
    println!("parsed: ${r.unwrap()}");
} else {
    println!("error: ${r.unwrap_err()}");
}
```

Para `?T`:
- `.is_some()` é `true` quando há um valor, `.is_none()` quando não há
- `.unwrap()` o retorna (entra em pânico se não houver nada)

```glide
let v: ?string = first_vowel("hello");
if v.is_some() {
    println!("got: ${v.unwrap()}");
} else {
    println!("no vowel");
}
```

> [!mistake] `.unwrap()` entra em pânico — proteja ou forneça um padrão
> `unwrap()` **não** é uma espiada silenciosa no payload. Se você o chamar no caso de falha, ele imprime `panic: called unwrap() on an err value` e **aborta o processo**. Isso é deliberado: uma falha não verificada deve travar de forma barulhenta, não te entregar um valor-lixo zerado. Só chame `.unwrap()` depois que `.is_ok()` / `.is_some()` tiver confirmado que há algo ali — ou use `?`, `??` ou `.unwrap_or(...)` (abaixo), que nunca entram em pânico.

## O operador `?`

Verificar `.is_err()` manualmente após cada chamada que pode falhar fica tedioso rápido:

```glide
fn pipeline(s: string) -> !i32 {
    let a: !i32 = parse_int(s);
    if a.is_err() { return err(a.unwrap_err()); }   // interrompe
    let b: !i32 = parse_int(/* outra coisa */ s);
    if b.is_err() { return err(b.unwrap_err()); }   // interrompe de novo
    return ok(a.unwrap() + b.unwrap());
}
```

O operador `?` colapsa esse padrão em um único caractere. Coloque-o logo após um valor `!T`:

```glide
fn pipeline(s: string) -> !i32 {
    let a = parse_int(s)?;    // err → retorna err; ok → desempacota para a, inferido como i32
    let b = parse_int(s)?;
    return ok(a + b);
}
```

O que `?` faz, mecanicamente:
1. Se o valor for o caso de erro (`.is_err()`), retorna esse erro da função que o envolve.
2. Caso contrário, avalia para o valor desempacotado.

Ele só funciona dentro de uma função que, ela mesma, retorna `!T` (ou `?T`, que tem semântica análoga para `none`).

> [!tip] `?` é o operador mais Glide de todos
> Se você levar uma coisa deste capítulo, leve esta: `?` é como Glide idiomático trata erros. Longas cadeias de `if x.is_err() { return err(...); }` costumam ser sinal de que você deveria usar `?` no lugar. A assinatura ainda anuncia "isso pode falhar"; o corpo apenas sai do caminho.

## O operador `??`: valores padrão

Às vezes você não se importa com o erro — você só quer um valor de fallback. `??` é o operador para isso:

```glide
let port: i32 = parse_int(env_get("PORT")) ?? 8080;
```

Se `parse_int` tiver sucesso, `port` recebe seu valor. Se falhar, `port` recebe `8080`. Sem `if`, sem `match`, sem retorno antecipado.

`??` também funciona com `?T`:

```glide
let first: string = first_vowel(input) ?? "no vowels";
```

O lado direito pode ser, ele mesmo, um *erro*. `?? err(msg)` converte um "nada" em uma falha de verdade, para que um `?` seguinte possa carregá-la para cima — uma forma limpa de transformar uma busca `?T` em um `!T`:

```glide
fn require(k: string) -> !i32 {
    let v: i32 = (lookup(k) ?? err("missing key"))?;   // none → err → propaga
    return ok(v);
}
```

## Mais formas de desempacotar: a família de métodos

`?` e `??` cobrem a maior parte do código, mas `!T` e `?T` carregam um conjunto mais completo de métodos para quando você quer extrair um valor sem um `if`. Nenhum deles, exceto `.unwrap()`/`.expect()`, pode entrar em pânico:

```glide
// Abre mão do erro, pega um fallback — nunca entra em pânico:
let port: i32 = parse_int("").unwrap_or(8080);

// Insista que deu certo; entre em pânico com a SUA mensagem se não deu:
let n: i32 = parse_int("42").expect("config value must parse");

// Transforma um "nada" de `?T` em um erro `!T` para o `?` carregar:
let asres: !i32 = lookup("x").ok_or("key not found");
```

A família completa:

- **`.unwrap_or(x)`** / **`.unwrap_or_else(f)`** — o valor, ou um fallback (uma constante, ou um computado por `f`).
- **`.expect(msg)`** — como `unwrap()`, mas a mensagem de pânico é sua.
- **`.map(f)`** — transforma o valor de sucesso/presente, deixando a falha intacta (`!T` → `!U`, `?T` → `?U`).
- **`.and_then(f)`** — encadeia outro passo que pode falhar; o próprio `f` retorna um `!U` (ou `?U`), e os erros fluem através.
- **`.ok_or(msg)`** — `?T` → `!T`, fornecendo a mensagem de erro para o caso `none`.
- **`.filter(pred)`** — `?T` → `?T`, caindo para `none` quando `pred` é falso.

> [!note] Também existe um `?!T` combinado
> Quando uma busca pode *falhar*, *acertar mas estar corrompida* ou *acertar limpo*, Glide compõe os dois tipos: `?!T` — "um valor, um erro, ou nada" — encaixa um result dentro de um option. Você alcança seu valor da mesma forma (`.is_some()` e então `.unwrap()`, ou `??` para um padrão). É uma forma de nicho; recorra a ela só quando os três desfechos forem genuinamente distintos.

## Construindo os valores

Os construtores são funções em letras minúsculas:

```glide
return ok(42);
return err("bad input");
return some("hi");
return none();
```

Todas as quatro são chamadas em minúsculas. `none()` não recebe argumento porque não há nada a envolver; as outras três recebem a coisa que envolvem.

## `defer` e `defer_err`

Quando uma função abre um recurso (um arquivo, uma conexão, uma alocação) ela normalmente precisa fechá-lo antes de retornar — *quer a função tenha tido sucesso ou não*. Glide tem duas palavras-chave para isso.

**`defer`** agenda um código para ser executado quando a função que o envolve sair, não importa como (retorno normal, propagação por `?`, `return` antecipado). É assim que você garante a limpeza:

```glide
fn process(path: string) -> !i32 {
    let f: *File = open(path)?;
    defer f.close();      // executa quando esta função retornar, ponto final

    let line: string = f.read_line()?;   // se isso falhar, f ainda será fechado
    return ok(line.len());
}
```

**`defer_err`** é a mesma ideia, mas só é acionado no **caminho de erro** — útil para ações compensatórias:

```glide
fn create_user(name: string) -> !User {
    let id: i64 = db_insert(name)?;
    defer_err db_delete(id);            // desfaz APENAS se algo abaixo falhar

    send_welcome_email(name)?;          // se isso falhar, o rollback é executado
    return ok(User { id: id, name: name });
}
```

Se `send_welcome_email` falhar, `defer_err` executa e a inserção parcial é desfeita. Se tudo der certo, `defer_err` é ignorado — o usuário permanece.

> [!tip] Quando usar `defer` vs `defer_err`
> `defer` para coisas que precisam acontecer independentemente (fechar um arquivo, liberar memória). `defer_err` para compensação que só faz sentido se outra coisa falhou (desfazer uma mudança parcialmente confirmada).

## Comparado ao try/except do Python

Considere este Python:

```python
def get_config(path):
    try:
        with open(path) as f:
            data = json.load(f)
        return data["port"]
    except FileNotFoundError:
        return 8080
    except json.JSONDecodeError as e:
        raise ValueError(f"bad JSON: {e}")
```

Em Glide, a mesma lógica fica assim:

```glide
import stdlib::fs::*;
import stdlib::json::*;

fn get_config(path: string) -> !i32 {
    let raw: string = fs_read_or_default(path, "");    // arquivo ausente → ""
    if raw.eq("") { return ok(8080); }                 // porta padrão
    let cfg: *JsonValue = JsonValue::parse(raw);
    let port: i32 = cfg.get_int("port")?;              // chave ausente/não inteira → propaga
    return ok(port);
}
```

Observe:
- `fs_read_or_default` colapsa o caso de "arquivo ausente" para um fallback inline — sem `try`/`except`.
- `cfg.get_int("port")` retorna `!i32`, então o `?` propaga um erro de "chave inexistente" / "não é um inteiro" — o chamador o vê como `!i32` com essa mensagem.
- O tipo de retorno `!i32` *anuncia* que esta função pode falhar. Quem a chama sabe imediatamente.

> [!mistake] Não tente simular exceções
> Resista a construir seu próprio mecanismo de pânico em cima de `!T`. O objetivo todo de erros como valores é que o tipo anuncia a falha. Se você se pegar querendo "lançar e esquecer," isso geralmente significa que você ainda não decidiu quem é responsável por tratar a falha — e essa decisão é o que torna um programa correto.

## Quando erros são verdadeiramente irrecuperáveis

Para estados genuinamente impossíveis ("o array está vazio aqui, o que meus invariantes proíbem"), use `panic!` ou `assert!` — eles imprimem uma mensagem com a localização no código-fonte e abortam o processo:

```glide
let v: *Vector<i32> = Vector::new();
v.push_all!(1, 2, 3);
if v.len() == 0 {
    panic!("this can't happen — I just pushed three elements");
}
```

Mas reserve isso para casos genuinamente "impossíveis". Qualquer coisa que um usuário ou a rede possa desencadear deve ser `!T` e propagar normalmente.

## Recapitulando

> [!recap]
> Glide **não tem exceções**. Falhas vivem nos tipos de retorno. Use `!T` para falhas com um motivo e `?T` para "pode ser nada." Verifique `.is_ok()` / `.is_some()` antes de `.unwrap()` (que entra em pânico na falha), ou use `?` para interromper automaticamente. `??` fornece um valor padrão — e `?? err(msg)` promove um "nada" a um erro de verdade. `.unwrap_or`, `.map`, `.and_then` e `.ok_or` completam o ferramental. `defer` executa a limpeza em qualquer saída; `defer_err` apenas no caminho de erro. `panic!` é para estados impossíveis, não para erros do usuário.

## Para onde ir agora

Você já sabe escrever funções que falham com segurança. O próximo capítulo — [Modelo de memória](/book/05-memory-model) — explica a outra metade da história de segurança do Glide: como a linguagem rastreia quem possui cada pedaço de memória sem um coletor de lixo, e sem anotações de tempo de vida como as do Rust.
