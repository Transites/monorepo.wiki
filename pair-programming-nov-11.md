16:00-17:40

* Murilo
* Enzo

revisão e merge do PR [!38](../pull/38)

WIP Consumir API do Strapi para os Verbetes [#40](../issues/40)

(e a gente viu que o strapi no heroku estava mesmo resetando os dados, acho que o murilo sabe resolver)

curl http://localhost:1337/api/person-articles/1?populate=* | python3 -m json.tool > tmp; cat tmp