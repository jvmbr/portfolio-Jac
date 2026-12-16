# Política de segurança

Este repositório público é destinado exclusivamente à apresentação profissional de projetos. Código-fonte, instaladores, binários, chaves de acesso, dados privados e ambientes internos não devem ser incluídos em arquivos, branches, releases, issues ou pull requests públicos.

## Controles

- Cada projeto deve permanecer em um repositório privado próprio, separado deste portfólio.
- Revisar integralmente os arquivos e o histórico antes de cada publicação. Não transferir histórico, branches nem arquivos compactados dos repositórios de desenvolvimento.
- O arquivo .gitignore usa uma lista restrita de formatos e caminhos permitidos para reduzir inclusões inadvertidas pelo Git local; não bloqueia uploads via web, arquivos já rastreados nem inclusões forçadas.
- A proteção de segredos do GitHub e o bloqueio de push de padrões reconhecidos complementam a revisão humana; não detectam toda informação confidencial.
- Não configurar credenciais de produção, deploy keys ou integrações de acesso desnecessárias neste portfólio.
- Em caso de publicação acidental, interromper novas divulgações, revogar/rotacionar credenciais expostas, revisar histórico e considerar a remoção apropriada do conteúdo. Excluir um arquivo em novo commit não elimina cópias ou o histórico anterior.

## Relatar um problema

Utilize a opção de relato privado de vulnerabilidades em **Security and quality**. Não cole credenciais, dados pessoais, capturas não sanitizadas ou detalhes exploráveis em espaços públicos.

Este portfólio não é um serviço de software em execução. Medidas como autenticação de API, senhas com hash, controle de tentativas de login e RLS devem ser avaliadas nos respectivos projetos privados, quando aplicáveis.
