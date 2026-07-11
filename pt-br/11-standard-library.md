<!-- desc: Um passeio guiado pelas baterias que o Glide inclui: strings e vetores (embutidos), depois hashmaps, iteradores, math, time, arquivos, ambiente e JSON via `stdlib::*`. As funções que você vai chamar de verdade. -->
# Um passeio pela biblioteca padrão

> [!learn]
> O que está disponível sem importar nada (strings, `Vector`) e o que fica por trás de `import stdlib::...`. As APIs do dia a dia: `HashMap`, os métodos funcionais de vetor (`map` / `filter` / `fold`), `math`, `time`, acesso a arquivos e ao ambiente, e leitura/escrita de JSON.

Você já conheceu a linguagem. Agora conheça a biblioteca. A maior parte dos programas reais passa o tempo chamando funções da biblioteca padrão — interpretando entradas, transformando coleções, lendo arquivos, conversando com JSON. Este capítulo é um passeio guiado pelas peças que você mais vai usar.

Uma regra antes de começar: **`string` e `Vector<T>` são embutidos** (sempre disponíveis), e **todo o resto precisa de um `import`**. O caminho de importação espelha o arquivo: `stdlib::hashmap` é um módulo, `stdlib::math` é outro.

## Strings

Os métodos de `string` não precisam de importação. Os que você vai usar o tempo todo:

```glide
let s: string = "  Hello, Glide  ";
println!(s.trim());                  // "Hello, Glide"
println!(s.trim().to_lower());       // "hello, glide"
println!(s.contains("Glide"));       // true
println!(s.replace("Glide", "World")); // "  Hello, World  "

let csv: string = "a,b,c";
let parts: *Vector<string> = csv.split(",");   // ["a", "b", "c"]
println!(parts.len());               // 3
```

Converter texto em números vem em dois sabores: um `parse_int` direto (retorna `0` para entradas inválidas) e um `try_parse_int` seguro (retorna `!i32` para que você trate a falha):

```glide
let n: i32 = "42".parse_int();           // 42
let r: !i32 = "oops".try_parse_int();    // err(...)
if r.is_ok() { println!(r.unwrap()); } else { println!("not a number"); }
```

> [!note] `!T` usa métodos, não campos
> Um resultado `!T` é inspecionado com `.is_ok()` / `.is_err()` e desempacotado com `.unwrap()` / `.unwrap_err()` / `.unwrap_or(x)` — os antigos campos `.ok` / `.val` / `.err` foram removidos. `unwrap()` **entra em pânico** num resultado com falha, então proteja-o com `.is_ok()` (ou propague com `?`). As opções seguem o mesmo padrão com `.is_some()` / `.is_none()`.

## Vetores

`Vector<T>` é a coleção principal — embutida, dinâmica, possui seus conteúdos. Além de `push` / `get` / `len`, ela traz um kit funcional completo:

```glide
let v: *Vector<i32> = Vector::new();
v.push_all!(1, 2, 3, 4, 5);

let doubled: *Vector<i32> = v.map(double);        // [2,4,6,8,10]
let evens:   *Vector<i32> = v.filter(is_even);    // [2,4]
let total:   i32          = v.fold(0, add);        // 15
println!(v.sum());                                 // 15 (apenas Vector<i32>)

fn double(x: i32) -> i32 { return x * 2; }
fn is_even(x: i32) -> bool { return x % 2 == 0; }
fn add(acc: i32, x: i32) -> i32 { return acc + x; }
```

`map`, `filter`, `fold`, `take`, `skip`, `any`, `all`, `find`, `reverse`, `extend` — todos recebem ponteiros de função simples (sem closures por enquanto). Para um `Vector<string>`, `.join(sep)` une tudo de volta em uma única string:

```glide
let words: *Vector<string> = Vector::new();
words.push_all!("rock", "the", "casbah");
println!(words.join(" "));     // "rock the casbah"
```

> [!note] `sum` / `max` / `min` são tipados
> Esses métodos existem nos tipos de elemento em que fazem sentido: `Vector<i32>` e `Vector<f64>` ganham `sum`; `Vector<string>` ganha `max` / `min` em ordem lexicográfica. `max` / `min` retornam `?T` — `none()` para um vetor vazio.

## HashMaps

`HashMap<V>` é uma tabela hash com **chaves do tipo string**; o valor pode ser qualquer tipo `V`. Importe-a assim:

```glide
import stdlib::hashmap::*;

fn main() -> i32 {
    let scores: *HashMap<i32> = HashMap::new();
    scores.insert("alice", 30);
    scores.insert("bob", 25);

    if scores.contains("alice") {
        println!("alice:", scores.get("alice"));   // 30
    }

    for k in scores.keys() {
        println!(k, "=>", scores.get(k));
    }
    return 0;
}
```

`insert`, `get`, `contains`, `remove`, `len`, `keys()`, `values()` e `entries()` (um `*Vector<*Pair<string, V>>`) cobrem quase tudo. As chaves são sempre `string`.

## Math

`stdlib::math` oferece os auxiliares numéricos que não são operadores:

```glide
import stdlib::math::*;

fn main() -> i32 {
    println!(ipow(2, 10));        // 1024  (potência inteira)
    println!(gcd(48, 36));        // 12
    println!(abs_int(-7));        // 7
    println!(max_int(3, 9));      // 9
    println!(min_f64(1.5, 2.5));  // 1.5
    return 0;
}
```

## Time

`stdlib::time` fornece um tipo `Duration` e acesso ao relógio:

```glide
import stdlib::time::*;

fn main() -> i32 {
    let d: Duration = Duration::from_secs(90);
    println!(d.to_string());      // "1m 30s"

    let sw: Stopwatch = Stopwatch::start();
    // ... faz o trabalho ...
    let elapsed: Duration = sw.elapsed();
    println!("took", elapsed.to_string());
    return 0;
}
```

`Duration::from_millis` / `from_secs` / `from_minutes` / `from_hours` constroem durações; `.add` / `.sub` combinam duas durações. Um `Stopwatch` é a forma limpa de medir o tempo decorrido — `Stopwatch::start()` e depois `sw.elapsed()`. (Lembre do capítulo de concorrência que `after(d)` transforma uma `Duration` em um canal de timeout.)

## Arquivos e o ambiente

`stdlib::fs` lê e escreve arquivos; `stdlib::env` acessa o ambiente do processo.

A API moderna de `fs` é **falível**: as funções retornam `!T` e roteiam suas falhas por [`stdlib::errors`](/book/04-errors-as-values), o modelo de erro centralizado compartilhado por toda a stdlib. O canal de erro é uma string formatada (`"fs: open: NotFound: … (os:2)"`) que `stdlib::errors` reinterpreta como um `ErrorKind` tipado.

```glide
import stdlib::fs;
import stdlib::errors::{kind_of};

fn main() -> i32 {
    let r: !string = fs::read_to_string("config.txt");
    if r.is_ok() {
        println!("config:", r.unwrap());
    } else {
        match kind_of(r.unwrap_err()) {   // ErrorKind
            NotFound => println!("no config file"),
            _        => println!("read failed"),
        }
    }

    if fs::write("out.txt", "generated by glide\n").is_err() {
        println!("write failed");
    }
    return 0;
}
```

O `fs` reescrito lhe dá `File` / `OpenOptions` para leituras e escritas por stream (`File::open`, `OpenOptions::new().write(true).create(true).open(path)`, `.read_to_string()`, `.seek(...)`), `metadata(path)` retornando um `Metadata`, e `read_dir(path)` para iterar um diretório — tudo como `!T` sobre `stdlib::errors`. Uma camada de auxiliares **planos, que retornam booleanos** (`fs_read`, `fs_write`, `fs_exists`, `fs_read_lines`, `fs_list(dir, suffix)`, `fs_mkdir_p`, `fs_read_or_default(path, fallback)`) também permanece para scripts rápidos em que você não precisa do tipo do erro.

```glide
import stdlib::env::*;

fn main() -> i32 {
    let home: string = env_get("HOME");       // "" se não definido
    if env_has("DEBUG") { println!("debug mode"); }
    return 0;
}
```

## JSON

`stdlib::json` analisa e constrói JSON por meio de um único tipo, `*JsonValue`. A leitura é o caso mais comum:

```glide
import stdlib::json::*;

fn main() -> i32 {
    let doc: *JsonValue = JsonValue::parse("{\"name\":\"alice\",\"age\":30}");

    // getters tipados retornam !T — trate o caso de ausência ou tipo errado:
    let name: !string = doc.get_string("name");
    if name.is_ok() { println!("name:", name.unwrap()); }   // alice

    let age: !i32 = doc.get_int("age");
    if age.is_ok() { println!("age:", age.unwrap()); }       // 30
    return 0;
}
```

Construir JSON funciona ao contrário — monte os valores e chame `emit()` para obter o texto:

```glide
import stdlib::json::*;

fn main() -> i32 {
    let obj: *JsonValue = JsonValue::object();
    obj.obj_set("id", JsonValue::int(7));
    obj.obj_set("ok", JsonValue::bool(true));
    println!(obj.emit());          // {"id":7,"ok":true}
    return 0;
}
```

> [!tip] `get_*` vs `opt_*` vs `as_*`
> `doc.get_int("age")` retorna `!i32` (erro se a chave estiver ausente ou não for um inteiro). `doc.opt_int("age")` retorna `?i32` (apenas `none()` se ausente — sem mensagem de erro). `doc.get("age").as_int()` extrai o valor bruto quando você já sabe que ele está lá. Prefira as formas com `!`/`?` quando a entrada não é confiável.

## O restante da biblioteca, capítulo por capítulo

Este passeio arranhamos a superfície. Os capítulos que se seguem são a **referência aprofundada** — cada função pública, com exemplos elaborados — um capítulo por módulo:

- [Gerenciamento de pacotes](/book/10-package-management) — a CLI `glide`, o manifesto `glide.glide` e `build/deps/`
- [Prelude](/book/12-prelude) — o que está em escopo sem nenhuma importação (`println!`, `format!`, a maquinaria de `!T`/`?T`)
- [Strings](/book/13-strings) · [Vetores](/book/14-vectors) · [Slices](/book/15-slices) (ponteiros gordos `[]T` / `[]u8`) · [Coleções](/book/16-collections) (`HashMap`, `HashSet`, `Pair`) · [Iteradores](/book/17-iter)
- [Math](/book/18-math) · [Time](/book/19-time)
- [Arquivos e I/O](/book/20-fs-io) · [OS](/book/21-os) · [Ambiente](/book/22-env) · [Processo](/book/23-process)
- [JSON](/book/24-json) · [Regex](/book/25-regex) · [Random](/book/26-random) · [Encoding e hashing](/book/27-encoding) (base64, hex, compress) · [Criptografia](/book/28-cryptography) (hashes, AEADs, troca de chaves e assinaturas em Glide puro)
- [Logging](/book/29-log) · [Primitivas de sincronização](/book/30-sync) · [CLI / argparse](/book/31-cli) · [Networking](/book/32-net) · [TLS e redes seguras](/book/33-tls-and-secure-networking) · [Mail](/book/34-mail) · [Sistema](/book/35-system)

O networking culmina em [Construindo um servidor HTTP](/book/36-http-server); testes ficam em [Testes e benchmarks](/book/37-testing-and-benchmarks).

> [!note] Autossuficiente na 0.9.2
> Toda a pilha de rede e segurança é **Glide puro** — sem OpenSSL, sem curl, sem cripto em C linkada. `stdlib::crypto` (SHA-2/HMAC, HKDF, ChaCha20-Poly1305, AES-GCM, X25519, P-256/P-384, RSA, X.509) e o [cliente e servidor TLS 1.2/1.3](/book/33-tls-and-secure-networking) sob `stdlib::net::tls` são escritos em Glide e rodam sobre o mesmo runtime do seu código.

## Recap

> [!recap]
> `string` e `Vector<T>` são embutidos; todo o resto é `import stdlib::<module>::*`. `Vector` traz um kit funcional (`map` / `filter` / `fold` / `find`, recebendo ponteiros de função). `HashMap<V>` tem chaves do tipo string. `math`, `time`, `fs`, `env` e `json` cobrem as necessidades do dia a dia — um `fs` falível sobre `stdlib::errors`, um tipo `Duration` e um único `*JsonValue` tanto para análise quanto para construção. Entradas não confiáveis → use os getters com `!T` / `?T`. Toda a pilha de rede + cripto (`stdlib::crypto`, `stdlib::net::tls`) é Glide puro.

## O que vem a seguir

Você já viu o formato da biblioteca. O próximo capítulo — [Prelude](/book/12-prelude) — inicia a referência módulo a módulo com o que está sempre em escopo, e os capítulos seguintes percorrem cada módulo `stdlib::` por vez.
