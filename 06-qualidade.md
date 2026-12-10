# Qualidade e testes

## Estratégia

Testes unitários e funcionais, validação de persistência em banco isolado, verificação de atomicidade, regressão incremental e homologação de fluxos pelo responsável pelo projeto.

## Evidências do marco de estabilidade

| Conjunto | Testes aprovados | Asserções |
|---|---:|---:|
| Cadastros integrados e serviços | 54 | 362 |
| Perfis de acesso | 7 | 27 |

Também foram registrados controles de sintaxe, integridade Git e recuperação de banco: 68 tabelas e 53 migrations recuperadas, sem falhas reportadas nesse procedimento.

## Limitações

Os números correspondem a execuções específicas registradas na documentação interna. Não representam a suíte integral nem comprovam ausência de defeitos. Testes complementares de autorização granular e edição integrada permanecem necessários.
