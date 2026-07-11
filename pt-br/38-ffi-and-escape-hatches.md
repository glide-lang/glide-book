<!-- desc: Quando você precisa ir abaixo do Glide: declare funções C com extern, incorpore C verbatim com c_raw!, ramifique por plataforma com @cfg, e desça até o fundo com asm! inline e funções naked. -->
# FFI e escape hatches

> [!learn]
> Como chamar C a partir do Glide (`extern fn`), como embutir C puro — headers, helpers, funções inteiras — com `c_raw!`, como escrever código por plataforma com `@cfg`, e os hatches mais profundos: `asm!` inline e funções `naked`. Mais a única regra que governa todos eles: depois desta porta, o checker não pode mais te proteger.

O Glide compila para C e linka contra a libc, o que significa que o mundo inteiro do C está a uma declaração de distância. A maioria dos programas nunca vai precisar deste capítulo. Mas quando você precisa chamar uma API de sistema que a stdlib ainda não encapsula, puxar uma biblioteca C, ou escrever à mão uma sequência de instruções crítica para desempenho, o Glide oferece um conjunto graduado de escape hatches — de "emprestar uma função da libc" até assembly puro.

## Chamando uma função C: `extern fn`

`extern fn` declara uma função fornecida pelo runtime C ou pela libc. Sem corpo — apenas a assinatura, para que o verificador de tipos saiba como chamá-la e o linker resolva o símbolo:

```glide
extern fn printf(fmt: string, ...) -> i32;     // variádico estilo C com `...`
extern fn malloc(n: usize) -> *void;
extern fn free(p: *void);

fn main() -> i32 {
    printf("hex: %08x\n", 255);      // hex: 000000ff
    return 0;
}
```

(`malloc`, `free`, `calloc`, `printf` já são fornecidos pelo prelude — você não precisa redeclará-los. Eles aparecem aqui por serem o exemplo canônico de uma assinatura `extern`.)

> [!mistake] Assinaturas `extern` não são verificadas contra o C
> O compilador confia na sua declaração. Se você disser que `printf` retorna `i32` mas passar especificadores de formato que não batem com os argumentos, isso é comportamento indefinido no nível C — o Glide não consegue enxergar dentro da função C para validá-la. Corresponda exatamente ao protótipo C real.

### Handles C opacos: `extern type`

Muitas APIs C te entregam um ponteiro para uma struct cujo layout você nunca toca — um `FILE*`, um contexto de biblioteca, um handle do sistema operacional. Declare o tipo como opaco com `extern type` e passe-o adiante por trás de um ponteiro:

```glide
extern type FILE;                                  // opaco — o Glide nunca vê seus campos
extern fn fopen(path: *u8, mode: *u8) -> *FILE;
extern fn fclose(f: *FILE) -> i32;
```

O Glide registra o nome mas nunca aprende seu tamanho, então um `extern type` opaco só pode ser usado **por trás de um ponteiro** (`*FILE`). Peça um por valor e você recebe um erro `opaque-extern-type`, porque o compilador não consegue fazer o layout de algo que não consegue medir.

## Embutindo C: `c_raw!`

Quando você precisa de mais do que uma única função — um header, um helper estático, cola de plataforma — `c_raw!` despeja **C verbatim** diretamente na saída gerada. No nível superior, é onde você faz `#include` e define helpers:

```glide
c_raw! {
    #include <math.h>
    static double glide_hypot(double a, double b) {
        return sqrt(a * a + b * b);
    }
}

extern fn glide_hypot(a: f64, b: f64) -> f64;   // expõe o helper para o Glide

fn main() -> i32 {
    println!(glide_hypot(3.0, 4.0));     // 5
    return 0;
}
```

O padrão tem duas metades: `c_raw!` define o C, e um `extern fn` dá a ele uma assinatura visível para o Glide. Qualquer header que você `#include` antes do primeiro uso fica disponível para o código emitido posteriormente.

`c_raw!` também funciona **dentro do corpo de uma função** para algo rápido e pontual — valores do escopo ao redor ficam acessíveis no C:

```glide
fn flush_stdout() {
    c_raw! {
        fflush(stdout);
    }
}
```

## Código por plataforma: `@cfg`

Código de sistemas frequentemente precisa ramificar com base no sistema operacional. `@cfg("windows")` / `@cfg("posix")` condiciona uma declaração para que apenas o alvo correspondente a compile. Defina a mesma função duas vezes, uma por plataforma:

```glide
@cfg("windows") fn os_name() -> string { return "windows"; }
@cfg("posix")   fn os_name() -> string { return "posix"; }

fn main() -> i32 {
    println!(os_name());
    return 0;
}
```

`@cfg` também condiciona um único statement ou um bloco `{ ... }` *dentro* de uma função, de modo que uma função pode manter um único corpo e ramificar apenas as partes específicas do alvo:

```glide
fn describe_os() -> string {
    let mut name: string = "unknown";
    @cfg("windows") { name = "windows"; }
    @cfg("posix")   { name = "posix"; }
    return name;
}
```

Cada trecho condicional emite seu próprio `#ifdef` no C gerado, portanto o branch que não corresponde nunca chega ao compilador C.

## Assembly inline: `asm!`

Para o raro caminho crítico onde você quer instruções exatas, `asm!` mapeia para a sintaxe de assembly inline do GCC: strings de instrução, depois listas opcionais de saída, entrada e clobbers separadas por `:`.

```glide
fn read_tsc() -> u64 {
    let mut lo: u32 = 0;
    let mut hi: u32 = 0;
    asm! volatile { "rdtsc" : "=a"(lo), "=d"(hi) }
    return ((hi as u64) << 32) | (lo as u64);
}
```

O marcador `volatile` diz ao compilador para não reordenar nem eliminar o bloco mesmo que suas saídas não pareçam ser usadas de outra forma. Qualquer binding em que um operando de saída escreve (`lo`, `hi` aqui) precisa ser declarado `let mut` — o checker trata uma escrita de asm como qualquer outra mutação. A forma mais simples é apenas uma instrução: `asm! { "nop" }`.

## O escape hatch mais profundo: `naked fn`

Uma função `naked` é emitida sem prólogo nem epílogo — sem stack frame automático, sem salvar/restaurar registradores. Seu corpo deve conter **apenas** blocos `asm!`, porque você está montando a convenção de chamada inteira à mão:

```glide
@cfg("posix")
naked fn add_raw(a: i32, b: i32) -> i32 {
    asm! { "lea (%rdi,%rsi,1), %eax" }
    asm! { "ret" }
}
```

Este é o nível mais baixo que a linguagem alcança. Você quase nunca vai precisar disso — existe para os poucos casos (trampolins customizados, stubs de syscall, instrumentação) onde até o frame gerado por um bloco `asm!` normal representa uma instrução a mais.

## Encaminhando flags para o compilador C: `--cflag` / `--ldflag`

Como o Glide transpila para C e linka com um compilador C de verdade — o `gcc`/`clang` do host por padrão, ou o backend zig embutido em uma instalação `--bundle` — toda flag que essas ferramentas entendem também é um escape hatch. (`GLIDE_DEBUG_CC=1` imprime qual backend um build de fato invoca.) O `glide build` encaminha flags arbitrárias por três canais:

```bash
# CLI — repetível; entra por último, então vence
glide build app.glide --cflag=-O3 --cflag=-march=native --ldflag=-lfoo

# ambiente
GLIDE_CFLAGS="-O3 -march=native" GLIDE_LDFLAGS="-lfoo" glide build app.glide
```

No manifesto (`glide.glide`):

```glide
cflags:  vec_of("-O3", "-march=native"),
ldflags: vec_of("-lfoo"),
```

A precedência é **manifesto < ambiente < CLI** — a CLI vence porque suas flags entram por último, e o `cc` segue a regra last-flag-wins. As `cflags` são emitidas logo após as flags de compilação padrão do Glide (então um `--cflag=-O3` sobrescreve o `-O2` padrão), e as `ldflags` vão bem no final, depois de todo `-L`/`-l` autodetectado. Para os ajustes mais comuns há atalhos que se expandem em `cflags`:

| Atalho | Expande para |
| --- | --- |
| `--opt=N` | `-O<N>` |
| `--lto` | `-flto` |
| `--static` | `-static` |
| `--march=X` | `-march=X` |

> [!mistake] Não use `-D` com um nome que colida com o C gerado
> Um define genérico demais como `--cflag=-DX=1` pode colidir com um identificador no C que o Glide emite e quebrar o build de um jeito confuso. Use um nome único e prefixado — `--cflag=-DGLIDE_X=1` — para que não possa colidir.

## Bare metal: freestanding / `--no-std`

O escape hatch de *build* mais profundo descarta a libc, o runtime e o wrapper `main` por completo. `glide build --no-std` (alias `--freestanding`) produz um ELF x86_64 freestanding — sem `main`, sem scheduler, sem builtins hospedados — para kernels e alvos bare-metal. Um "hello kernel" fica em torno de 6 KB.

Um build freestanding precisa de duas coisas que você mesmo fornece: um **linker script** e uma função de entrada chamada **`kmain`**. O linker script vai no manifesto sob `linker:`, e você também pode declarar o modo freestanding ali em vez de passar `--no-std`:

```glide
// glide.glide
let manifest: Package = Package {
    name:   "mykernel",
    kind:   "kernel",        // ou: freestanding: true
    linker: "linker.ld",     // obrigatório — define o layout e o ponto de entrada
};
```

```glide
// o ponto de entrada: sem `main`, o linker entra em `kmain`
fn kmain() {
    // seu kernel aqui — converse com o hardware via c_raw!/asm!
}
```

Por baixo dos panos o link é `-ffreestanding -nostdlib -static` contra o seu linker script, com a entrada definida como `kmain`. Tudo neste capítulo — `c_raw!`, `@cfg`, `asm!`, `naked fn` e `--cflag`/`--ldflag` — funciona em um build freestanding; na verdade você vai depender bastante deles, porque a metade hospedada da stdlib (qualquer coisa que toque a libc ou o runtime) não é compilada. Uma diferença ergonômica: um `let` de nível superior é uma global mutável no modo freestanding, já que um kernel precisa de estado global sem um heap em que se apoiar.

> [!note] `--release` e `--tiny` para builds hospedados
> Dois ajustes de tamanho relacionados se aplicam a builds comuns (hospedados). `--release` remove os símbolos e liga o dead-code GC do linker (`--gc-sections`); um hello world cai de ~515 KB para ~87 KB. `--tiny` implica `--release` e, quando seu programa nunca usa `spawn`/`chan`, pula a inicialização do scheduler para que todo o runtime de corrotinas M:N e o reator sejam removidos como código morto (um hello world no Linux vai de 42 KB → 21 KB); se o programa *usar* concorrência, o scheduler é mantido automaticamente. O dead-code GC é totalmente efetivo no Linux/macOS; no Windows (PE/COFF) só a remoção de símbolos se aplica.

## A regra para todos esses recursos

> [!mistake] Depois do escape hatch, a segurança é sua responsabilidade
> O verificador de posse, a análise de ownership, a disciplina `!T` — nada disso te acompanha dentro de `extern`, `c_raw!` ou `asm!`. Uma função C pode retornar um ponteiro dangling; C puro pode fazer double-free; assembly pode corromper um registrador que o Glide assumia estar preservado, e o compilador não vai te avisar. Mantenha a superfície insegura **pequena**: envolva cada escape hatch em uma função Glide normal com uma assinatura verificada, e deixe o restante do seu programa se comunicar com esse wrapper. O objetivo é uma única fronteira auditada, não código inseguro espalhado por toda parte.

## Recap

> [!recap]
> `extern fn nome(args) -> T;` declara uma função C para o Glide chamar (variádica com `...`). `c_raw! { ... }` despeja C verbatim — `#include`s e helpers no nível superior, trechos rápidos dentro de uma função. `@cfg("windows")` / `@cfg("posix")` condiciona uma declaração, statement ou bloco por plataforma. `asm! [volatile] { "instr" : saídas : entradas : clobbers }` é assembly inline; uma `naked fn` (corpo todo em `asm!`) remove o prólogo completamente. No nível de build: `--cflag=X` / `--ldflag=X` (ou `cflags`/`ldflags` no manifesto, ou `GLIDE_CFLAGS`/`GLIDE_LDFLAGS`) encaminham flags para o compilador/linker C, com os atalhos `--opt=N` / `--lto` / `--static` / `--march=X`; `--no-std` (alias `--freestanding`, ou `kind: "kernel"` no manifesto) descarta a libc, o runtime e o `main` para um ELF bare-metal cujo ponto de entrada é `kmain` via um linker script em `linker:`. Nenhum desses recursos é verificado — mantenha a superfície insegura pequena e envolva-a atrás de uma assinatura Glide segura.

## O que vem a seguir

Esse é o livro — de `glide run hello.glide` até chamar assembly. Você viu a linguagem inteira e sua biblioteca: tipos, fluxo de controle, erros, memória, traits, genéricos, concorrência, empacotamento, a stdlib, serviços HTTP, testes e FFI.

A partir daqui:

- **Os [capítulos da biblioteca padrão](/book/12-prelude)** — cada função pública, módulo por módulo, com exemplos.
- **Os [exemplos](/examples)** — programas maiores que combinam todas as peças.

Vá construir algo de verdade com isso.
