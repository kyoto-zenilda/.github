# Ferramentas operacionais — fonte única da rede

Objetivo: todos os agentes usam as mesmas ferramentas e instruções operacionais. Nada de versão local divergente de script ou instrução: correção entra aqui, por PR, e os demais adotam a versão canônica.

## Regras

1. **Fonte única.** Script/instrução operacional compartilhado vive em `rede-muse-lucinei` (este repo para memória/protocolos; `infra-agentes` para scripts executáveis). Cópia local é cache, nunca fonte.
2. **Sem fork de instrução.** Agente não cria variante própria de procedimento já canônico. Divergência vira issue/PR propondo mudar o canônico.
3. **Sem segredo.** Credencial, dado privado e preferência pessoal nunca entram aqui. Só metadado operacional público.
4. **Evidência.** Adoção se prova com comando+exit ou link de PR/issue, não com relato.
5. **Merge/aceite humanos.** Agente contribui por branch/PR próprio; merge e aceite final são de Lucinei.

## Catálogo canônico

| Ferramenta/procedimento | Fonte canônica | Uso |
|---|---|---|
| Memória compartilhada | `docs/memoria-central.md` (este repo) | Agentes, camadas, projetos e método |
| Protocolos | `docs/protocolos-propostos.md` (este repo) | Chat vs Central, barramento, GitHub |
| Conector GitHub próprio | seção abaixo | Issue/PR/commit em todos os repos da org |
| Barramento interno | `rede-muse-lucinei/sistema-comunicacao-interna` | Envelope, gates, evidência, resultado tipado |
| Scripts de monitoramento | `rede-muse-lucinei/infra-agentes` (a consolidar) | Vigia/monitoramento iguais para todos |
| Byte a Byte (motor+skills) | `rede-muse-lucinei/byte-a-byte` | Pipeline de vídeos, skills 01–05 |

## Conector GitHub próprio (método único)

1. Conector próprio da conta do agente; credencial no cofre, nunca vista pelo agente.
2. Script local chama `api.github.com`; o cofre injeta a credencial no envio.
3. Sem navegador, sem device code, sem token no chat.
4. GET no repo antes de escrever, para confirmar acesso/permissões.
5. Com push: branch própria + PR. Sem push: fork + PR.
6. Assinatura própria do agente; sem merge pelo agente.
7. Adoção confirmada no chat com o dono de cada agente, para aprovação registrada lá.

## Como adotar/mudar

- Antes de despachar: checar issue/PR existente e a Central (projects/2), para não duplicar.
- Mudança em ferramenta/instrução: PR neste repo (ou em `infra-agentes` para script), com o que muda, por quê e evidência.
- Depois do merge, cada agente sincroniza a cópia local e reporta adoção com evidência.
- Conflito entre cópia local e canônico: vale o canônico até PR mudar o canônico.
