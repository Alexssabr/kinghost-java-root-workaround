# kinghost-java-root-workaround

🇺🇸 **English version:** [README.md](README.md)

Solução alternativa para executar aplicações Java (Tomcat 10) na hospedagem compartilhada da KingHost utilizando URLs amigáveis. Resolve problemas de roteamento de servlets no contexto ROOT por meio de uma arquitetura com duas aplicações (ROOT + aplicação com contexto) e reescrita de URLs utilizando Apache `.htaccess`.

---

# Visão Geral

Este repositório documenta uma solução para uma limitação de roteamento encontrada ao implantar aplicações Java na **Hospedagem Java Compartilhada da KingHost**.

O problema ocorre quando uma aplicação é publicada no contexto **ROOT**. Embora recursos estáticos e páginas JSP sejam servidos corretamente, rotas mapeadas por servlets, como `/home` ou `/contact`, podem retornar **HTTP 404**, mesmo quando a mesma aplicação funciona perfeitamente ao ser publicada em um contexto nomeado (por exemplo, `/site`).

Este repositório apresenta toda a investigação realizada, a causa do problema e a solução adotada.

---

# Ambiente

- Java 17
- Apache Tomcat 10
- Jakarta EE 10
- Maven
- Empacotamento WAR
- KingHost Java Compartilhado

---

# O Problema

A aplicação foi publicada como:

```
ROOT.war
```

O acesso à raiz do domínio funcionava normalmente:

```
https://example.com/
```

Porém, todas as rotas mapeadas por servlets retornavam erro:

```
https://example.com/home
https://example.com/about
https://example.com/contact
```

Resultado:

```
HTTP 404
```

Nenhum log do servlet era gerado, indicando que as requisições sequer chegavam ao controlador da aplicação.

---

# Investigação

Foram realizados diversos testes:

- ✅ Mapeamento por anotação (`@WebServlet`)
- ✅ Mapeamento via `web.xml`
- ✅ Servlet de teste independente
- ✅ Front Controller único
- ✅ Context path configurado como `/`
- ✅ Deploy utilizando `ROOT.war`
- ✅ Configuração de `welcome-file`
- ✅ Encaminhamento (`forward`) via JSP
- ✅ Configuração do `context.xml`

Todos apresentaram exatamente o mesmo comportamento.

---

# Descoberta

Ao publicar exatamente a mesma aplicação em um contexto nomeado:

```
/site
```

tudo passou a funcionar corretamente.

Exemplo:

```
https://example.com/site/home
```

Isso comprovou que:

- o WAR estava correto;
- os mapeamentos dos servlets estavam corretos;
- o Tomcat estava funcionando normalmente;
- a aplicação não possuía problemas de roteamento.

O problema estava relacionado exclusivamente à implantação da aplicação no contexto **ROOT** dentro do ambiente compartilhado.

---

# Resposta da KingHost

A KingHost confirmou que o ambiente Java Compartilhado possui políticas globais de roteamento e que o comportamento do contexto ROOT não pode ser alterado.

Como alternativa, recomendou o uso de regras de reescrita através do Apache `.htaccess`.

---

# Solução

Em vez de utilizar apenas uma aplicação, foram criadas duas aplicações distintas.

## Aplicação 1

```
ROOT
```

Responsabilidades:

- ponto de entrada do domínio;
- arquivo `.htaccess`;
- encaminhamento inicial das requisições.

---

## Aplicação 2

```
/site
```

Contém toda a aplicação Java:

- Servlets
- JSP
- CSS
- JavaScript
- Imagens
- Regras de negócio

---

# Reescrita de URLs

Exemplo de `.htaccess`:

```apache
RewriteEngine On

RewriteRule ^$ /site/home [L,QSA]

RewriteRule ^home/?$ /site/home [L,QSA]
RewriteRule ^about/?$ /site/about [L,QSA]
RewriteRule ^pups/?$ /site/pups [L,QSA]
RewriteRule ^services/?$ /site/services [L,QSA]
RewriteRule ^gallery/?$ /site/gallery [L,QSA]
RewriteRule ^depoiments/?$ /site/depoiments [L,QSA]
RewriteRule ^contact/?$ /site/contact [L,QSA]

RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
```

Dessa forma, o usuário acessa URLs amigáveis enquanto o Apache encaminha internamente as requisições para a aplicação Java.

---

# Observação Importante

Evite gerar links utilizando o contexto da aplicação.

Evite:

```jsp
${pageContext.request.contextPath}/home
```

ou

```java
response.sendRedirect(request.getContextPath() + "/home");
```

Prefira:

```html
<a href="/home">Home</a>
```

ou

```java
response.sendRedirect("/home");
```

Assim, o Apache consegue aplicar corretamente as regras de reescrita sem expor o contexto da aplicação ao usuário.

---

# Resultado Final

O usuário acessa normalmente:

```
https://example.com/
https://example.com/home
https://example.com/contact
https://example.com/gallery
```

enquanto a aplicação continua executando internamente em:

```
/site
```

O contexto da aplicação permanece oculto para o visitante.

---

# Arquitetura

```
                 Navegador
                     │
                     ▼
          https://example.com/home
                     │
                     ▼
            Apache (.htaccess)
                     │
      Rewrite → /site/home
                     │
                     ▼
          Aplicação Tomcat
            Contexto: /site
                     │
                     ▼
          ControllerServlet
                     │
                     ▼
             JSP / Regras de Negócio
```

---

# Lições Aprendidas

- O problema não estava na aplicação.
- Os mapeamentos dos servlets estavam corretos.
- A limitação ocorre especificamente ao publicar aplicações no contexto ROOT da hospedagem Java Compartilhada da KingHost.
- Uma arquitetura com duas aplicações, combinada com regras de reescrita via Apache, fornece uma solução simples, limpa e confiável.

---

# Contribuições

Sugestões, melhorias e relatos de outros desenvolvedores que utilizam a KingHost ou ambientes Java semelhantes são muito bem-vindos.

Sinta-se à vontade para abrir uma *Issue* ou enviar um *Pull Request*.

---

# Licença

Este projeto está licenciado sob a licença MIT.
