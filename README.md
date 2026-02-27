# Modelo-relacional-do-zero

A seguir está um código completo em Python que serve como base para gerar um esquema conceitual (entidades, atributos, relacionamentos) a partir de uma narrativa. Ele inclui:

- Estruturas de dados (Entidade, Atributo, Relacionamento).
- Um gerador simples que transforma uma entrada estruturada (não apenas texto livre) em JSON e em um diagrama Graphviz (DOT).
- Um exemplo de narrativa estruturada para ilustrar.
- Extensões fáceis de adaptar para incluir parsing de texto livre (linguagem natural) no futuro.

Observação: parsing de narrativas em linguagem natural é complexo; este código já oferece um esqueleto sólido e demonstra uma abordagem orientada a dados (estrutura explícita) para facilitar a geração automática do esquema conceitual.

```python
# esquema_conceitual.py
from dataclasses import dataclass, field
from typing import List, Dict, Optional
import json

# ----------------------------
# Estruturas de dados
# ----------------------------

@dataclass
class Atributo:
    nome: str
    tipo: Optional[str] = None
    chave: bool = False          # identificador/PK
    unico: bool = False          # unique
    obrigatorio: bool = False
    descricao: Optional[str] = None

@dataclass
class Entidade:
    nome: str
    atributos: List[Atributo] = field(default_factory=list)
    # opcional: chave primária composta (lista de nomes de atributos)
    chave_primaria: List[str] = field(default_factory=list)

@dataclass
class Relacionamento:
    nome: str
    entidades: List[str]  # nomes das entidades envolvidas
    cardinalidades: List[str]  # por entidade, ex: "1", "N", "0..1", etc.
    descricao: Optional[str] = None
    atributos: List[Atributo] = field(default_factory=list)

@dataclass
class EsquemaConceitual:
    entidades: List[Entidade] = field(default_factory=list)
    relacionamentos: List[Relacionamento] = field(default_factory=list)

# ----------------------------
# Geradores/serializadores
# ----------------------------

def to_json(esquema: EsquemaConceitual) -> str:
    def ent_to_dict(e: Entidade):
        return {
            "nome": e.nome,
            "atributos": [
                {
                    "nome": a.nome,
                    "tipo": a.tipo,
                    "chave": a.chave,
                    "unico": a.unico,
                    "obrigatorio": a.obrigatorio,
                    "descricao": a.descricao
                } for a in e.atributos
            ],
            "chave_primaria": e.chave_primaria
        }

    def rel_to_dict(r: Relacionamento):
        return {
            "nome": r.nome,
            "entidades": r.entidades,
            "cardinalidades": r.cardinalidades,
            "descricao": r.descricao,
            "atributos": [
                {"nome": a.nome, "tipo": a.tipo} for a in r.atributos
            ]
        }

    return json.dumps({
        "entidades": [ent_to_dict(e) for e in esquema.entidades],
        "relacionamentos": [rel_to_dict(r) for r in esquema.relacionamentos]
    }, ensure_ascii=False, indent=2)

def to_dot(esquema: EsquemaConceitual) -> str:
    lines = ["digraph EsquemaConceitual {", "  node [shape=record];"]
    # Entidades
    for e in esquema.entidades:
        atrs = "\\l".join([f"{a.nome}{' : ' + a.tipo if a.tipo else ''}" for a in e.atributos]) + "\\l"
        lines.append(f'  {e.nome} [label="{{{e.nome}|{atrs}}}"];')
    # Relacionamentos simples (nomenclatura textual)
    for r in esquema.relacionamentos:
        ent_seq = " | ".join(r.entidades)
        lines.append(f'  {r.nome} [shape=oval, label="{r.nome}: {ent_seq}"];')
    lines.append("}")
    return "\n".join(lines)

# ----------------------------
# Exemplo de uso (narrativa estruturada)
# ----------------------------

def exemplo_producao():
    # Definição de entidades
    cli = Entidade(
        nome="Cliente",
        atributos=[
            Atributo("id_cliente", tipo="INT", chave=True, obrigatorio=True, descricao="Identificador do cliente"),
            Atributo("nome", tipo="VARCHAR(100)", obrigatorio=True),
            Atributo("email", tipo="VARCHAR(100)", unico=True),
            Atributo("telefone", tipo="VARCHAR(20)"),
            Atributo("data_registro", tipo="DATE")
        ],
        chave_primaria=["id_cliente"]
    )

    prod = Entidade(
        nome="Produto",
        atributos=[
            Atributo("id_produto", tipo="INT", chave=True, obrigatorio=True),
            Atributo("nome", tipo="VARCHAR(100)", obrigatorio=True),
            Atributo("descricao", tipo="TEXT"),
            Atributo("preco", tipo="DECIMAL(10,2)", obrigatorio=True),
            Atributo("estoque", tipo="INT", obrigatorio=True)
        ],
        chave_primaria=["id_produto"]
    )

    ped = Entidade(
        nome="Pedido",
        atributos=[
            Atributo("id_pedido", tipo="INT", chave=True, obrigatorio=True),
            Atributo("data_pedido", tipo="DATE", obrigatorio=True),
            Atributo("total", tipo="DECIMAL(12,2)", obrigatorio=True),
            Atributo("status", tipo="VARCHAR(20)", obrigatorio=True)
        ],
        chave_primaria=["id_pedido"]
    )

    item = Entidade(
        nome="ItemPedido",
        atributos=[
            Atributo("id_item", tipo="INT", chave=True, obrigatorio=True),
            Atributo("quantidade", tipo="INT", obrigatorio=True),
            Atributo("preco_unitario", tipo="DECIMAL(10,2)", obrigatorio=True)
        ],
        chave_primaria=["id_item"]
    )

    entidades = [cli, prod, ped, item]

    # Relacionamentos (exemplos simples)
    r1 = Relacionamento(
        nome="faz",
        entidades=["Cliente", "Pedido"],
        cardinalidades=["1", "N"],
        descricao="Um Cliente pode fazer vários Pedidos",
        atributos=[]
    )

    r2 = Relacionamento(
        nome="contém",
        entidades=["Pedido", "ItemPedido"],
        cardinalidades=["1", "N"],
        descricao="Um Pedido contém vários Itens",
    )

    r3 = Relacionamento(
        nome="referencia_produto",
        entidades=["ItemPedido", "Produto"],
        cardinalidades=["N", "1"],
        descricao="Cada ItemPedido referencia um Produto",
    )

    esquema = EsquemaConceitual(entidades=entidades, relacionamentos=[r1, r2, r3])
    return esquema

# ----------------------------
# Execução de demonstração
# ----------------------------
if __name__ == "__main__":
    esquema = exemplo_producao()

    print("JSON do Esquema Conceitual:")
    print(to_json(esquema))
    print("\nDiagrama DOT (Graphviz):")
    print(to_dot(esquema))
```

Como usar
- Você pode salvar este código como esquema_conceitual.py.
- Execute: python esquema_conceitual.py
- O script imprime:
  - O esquema em JSON (entidades, atributos, chaves, relacionamentos).
  - Uma representação em DOT para gerar um diagrama com Graphviz (dot -Tpng -o esquema.png esquema.dot, por exemplo).

Extensões rápidas que você pode adicionar
- Parser de narrativa em linguagem natural:
  - Inserir uma função parse_narrativa(texto) que retorne uma EsquemaConceitual preenchido.
  - Pode começar com regras simples: detectar nomes de entidades (substantivos próprios) e relacionamentos (verbos entre substantivos).
- Validações/integração de regras de negócio:
  - Verificar que todas as entidades referenciadas em relacionamentos existem.
  - Garantir que as chaves primárias estejam presentes.
- Exportar para SQL:
  - Gerar scripts CREATE TABLE com chaves primárias/estrangeiras a partir do esquema.
- UI simples (opcional):
  - Uma pequena interface CLI ou GUI para editar entidades/relacionamentos e regerar o esquema.
