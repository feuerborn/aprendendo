# Glossário — Aula 0: Como a internet funciona

**Cliente:** o programa que faz o pedido; no caso, o navegador.

**Servidor:** o computador que hospeda o site e responde aos pedidos dos clientes.

**DNS:** o sistema que traduz o nome do site no seu endereço IP, direcionando para o local correto.

**Endereço IP:** um número que identifica um dispositivo na rede, seja um computador ou o servidor de um site. Existem dois formatos: IPv4 (ex.: 195.200.68.224) e IPv6 (mais longo, ex.: 2a02:ec80:700:ed1a::1).

**HTTP/HTTPS:** o protocolo, ou seja, as regras da conversa entre computadores. No HTTPS a conversa é criptografada; sem ele, os dados (como senhas) viajam em texto puro e podem ser lidos por quem estiver na mesma rede.

**Código de status:** a resposta que o servidor envia a um pedido, dizendo se foi possível atendê-lo.
- 2xx: sucesso (200 = deu certo)
- 3xx: redirecionamento ou "use o que você já tem" (304 = não modificado, use o cache)
- 4xx: erro de quem pediu (404 = não encontrado)
- 5xx: erro do servidor (500 = erro interno)

**Cache:** a cópia que o navegador guarda no computador para abrir o site mais rápido.

**HTML:** a linguagem responsável pelo que está na página: títulos, textos, botões. A estrutura.

**CSS:** a linguagem responsável pela parte visual: cores, fontes, tamanhos. A aparência.

**JavaScript:** a linguagem que permite a interação entre o usuário e o site. O comportamento. Quem executa o JavaScript é o navegador. (Não confundir com Java, que é outra linguagem.)

**DOM:** a cópia da página que o navegador monta no computador a partir do HTML. Mudanças feitas nele (como na aba Elements) somem ao recarregar.

**Front-end:** o que roda no navegador e o usuário vê. HTML, CSS e JavaScript são linguagens de front-end.

**Back-end:** a lógica que roda no servidor: calcula preços, confere estoque, processa pagamentos. Validações importantes precisam acontecer aqui, porque o front-end pode ser alterado pelo usuário.

**Banco de dados:** o lugar que guarda as informações (produtos, preços, estoque, histórico de compras) e responde quando o back-end pergunta.

**Commit:** uma foto do projeto guardada no histórico local.