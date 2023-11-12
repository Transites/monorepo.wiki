16:00-17:40

* Murilo
* Enzo

revisão e merge do PR [!38](../pull/38)

WIP Consumir API do Strapi para os Verbetes [#40](../issues/40)

(e a gente conferiu que o strapi no heroku estava mesmo resetando os dados, acho que o murilo vai resolver depois)

fiz isto aqui depois da reunião, está no branch 'article-with-strapi'

frontend |  Strapi
:-------:|:---------:
![image](https://github.com/Transites/monorepo/assets/41664930/fd2510d9-9a80-4dc0-9543-cd1ee40f486b)  |  ![image](https://github.com/Transites/monorepo/assets/41664930/a91a40cd-a4ba-42f9-8dfe-61587cbf799a)

Dados do strapi só pra testar o frontend (usei o strapi local) [export_20231112050825.tar.gz](https://github.com/Transites/monorepo/files/13327542/export_20231112050825.tar.gz)
 
docs para [exportar](https://docs.strapi.io/dev-docs/data-management/export) os dados e gerar o arquivo acima (`npm run strapi export -- --no-encrypt`)

docs para [importar](https://docs.strapi.io/dev-docs/data-management/import) os dados (não testei rs)

Teste da API para pegar o verbete pessoa de id 1

`curl http://localhost:1337/api/person-articles/1?populate=* | python3 -m json.tool > tmp; cat tmp`