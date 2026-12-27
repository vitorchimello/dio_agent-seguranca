# dio_agent-seguranca

O DIO agent. foi colocado com especialização em segurança da importação para ajudar o aluno a aprender e tirar duvidas em vez de responder direto se algo é seguro. ele entende o contexto, avalia probabilidadesm impactos e severidade e orienta a correção.
 A gravidade de uma falha depende do contexto. A mesma vulnerabilidade pesa mais num sistema aberto a internet do que em um laboratório isolado. quem só recebe o codigo corrigido não aprende a fazer a avaliação


Arquivos criados: 
skill/vunerability-analysis/SKILL.md    : processo de análise e formato de saida
skill/vunerability-analysis//README.md  :explica a skill para pessoas
skill/vunerability-analysis/cenarios.md : Seis cenarios de teste e um exemplo de saida
skill/security-testing/SKILL.md  : teste defensivos com escopo autorizado
skill/cybersecurity-path/SKILL.md : trilha de estudos em cibersegurança
skill/secure-change-review/SKILL.md  : revisao de mudanças antes da produção
skill/securi-change-review/assets/security.yml : modelo de pipeline para GitHub actions
agent/knowiedge/secyrity-basics.md  : vunerabilidade, ameaça, risco triade CIA, boas praticas e ética


    COMO USAR O AGENTE NO HARNESS


1.Intale um harness seguindo  a documentação do antigravity.google/docs
2.Extraia o arquivo dio-agent-seguranca.zip
3.Abra no harness a pasta dio-agent-main, a que contem o agents.md
4. converta nomralmente o agente escolhe a skill sozinho

MELHORIA ESCOLHIDA 

 Foi levar a analise para o desenvolvimento, verificando cada alteração antes da produção. Assim a falha pode ser encontrada quando ainda é barata de corrigir, sem depender de alguem lembrar de perguntar.

A skill secure-change-review analisa o diff e da um parecer, bloquear, aprovar com resalva, ou sem achados no que foi revisado
Modelo security.yml roda a cada pull request o gitleaks e o semgrep


   LIMITAÇÕES:

O comportamento do agente ainda não foi testado e execução do pipeline no GitHub ainda não foram testados. Tambem ferramentas automaticas deixam falhas logicas e de controle de acesso 

