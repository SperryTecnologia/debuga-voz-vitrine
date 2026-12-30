# Segurança

[Voltar ao início](../README.md) · [English](en/security.md)

Como o Debuga Voz cuida da segurança, em linhas gerais. Não publicamos detalhes de configuração, limites de proteção nem regras contra fraude, porque isso ajudaria quem quer burlar o serviço.

## Ligações e ramais

- **Áudio criptografado (SRTP) nos ramais,** ligado por padrão em todos os planos.
- **Conexão dos ramais protegida (TLS).** Telefones de mesa precisam aceitar TLS e SRTP para funcionar.
- **As ligações não são gravadas.** O histórico guarda quem ligou, quando, quem atendeu e um resumo curto do pedido.
- **A assistente só passa a ligação para destinos que a empresa cadastrou.**
- **A assistente se apresenta como assistente virtual.** Quem liga sabe com quem está falando.

## Conta e painel

- **Entrada sem senha:** por código enviado ao e-mail ou pela conta Google. Não há senha para vazar.
- **Verificação em duas etapas** opcional, com aplicativo autenticador.
- **Sessões protegidas,** que expiram e podem ser encerradas pelo próprio cliente.
- **Cada empresa só acessa o que é dela.** A separação entre clientes é conferida no servidor em cada pedido.
- **Ações sensíveis pedem confirmação,** como cancelar o plano ou encerrar a conta.

## Pagamento

- **Feito pela Stripe.** Os dados do cartão são digitados direto no ambiente da Stripe e não ficam guardados conosco.
- **Só vale como pago o que a Stripe confirma** por um aviso assinado. A página de retorno, sozinha, não libera nada.
- **O saldo de minutos vem de um livro-caixa:** cada entrada e cada saída fica registrada e pode ser conferida.

## WhatsApp

- **Conexão pela API oficial da Meta.**
- **A assistente responde texto.** Ela não ouve áudios e não abre fotos.

## Dados e privacidade

- **Guardamos o mínimo necessário** para o serviço funcionar e para a empresa acompanhar o atendimento.
- **Histórico de ligações por até 12 meses.**
- **Para o CRM vai só o que é da ligação:** contato, ligação e tarefa de retorno.
- **O cliente apaga o que é dele** pelo painel e pode encerrar a conta sozinho.
- A política completa está em [voz.debuga.ai/privacidade](https://voz.debuga.ai/privacidade).

## Operação

- **Ambientes separados** para a loja e para a central, ligados por um canal privado e criptografado.
- **Serviços rodando com o mínimo de permissões.**
- **Cópias de segurança diárias,** criptografadas, com uma cópia fora dos servidores.
- **Monitoramento contínuo,** com aviso automático de queda, de erro e de uso fora do normal.
- **Proteção contra abuso** nas ligações, no site e nas compras. Os detalhes não são públicos.
- **Revisões de segurança periódicas,** com correção antes de cada publicação.
- **Segredos fora do código.** Chaves e senhas não ficam no repositório.

## O que o serviço não faz

Para ser claro com quem avalia o produto:

- **Não liga para números de emergência** (190, 192, 193). Para emergência, use outro telefone.
- **Não substitui uma pessoa em assuntos delicados.** A empresa decide o que a assistente responde e o que ela passa para a equipe.
- **Resumos e recados são automáticos e podem ter erros.**

## Avisar sobre uma falha

Achou algo que parece uma falha de segurança? Veja como avisar em [SECURITY.md](../SECURITY.md). Agradecemos a quem avisa com responsabilidade.
