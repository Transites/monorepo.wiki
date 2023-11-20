# Murilo, Enzo (16h-18h +2h)

revisão e merge do PR [!38](../pull/38)

WIP Consumir API do Strapi para os Verbetes [#40](../issues/40)

(e a gente conferiu que o strapi no heroku estava mesmo resetando os dados, acho que o murilo vai resolver depois)

fiz isto aqui depois da reunião, está no branch 'article-with-strapi'

![image](https://github.com/Transites/monorepo/assets/41664930/ea249348-38a7-49dc-9528-08346308e245)

Dados do strapi só pra testar o frontend

[export_20231112140652.tar.gz](https://github.com/Transites/monorepo/files/13328657/export_20231112140652.tar.gz)
 
docs para [exportar](https://docs.strapi.io/dev-docs/data-management/export) os dados e gerar o arquivo acima (`npm run strapi export -- --no-encrypt`)

docs para [importar](https://docs.strapi.io/dev-docs/data-management/import) os dados (não testei rs)

Teste da API para pegar o verbete pessoa de id 1

`curl http://localhost:1337/api/person-articles/1?populate=* | python3 -m json.tool > tmp; cat tmp`