Para fazer um consulta no banco ORACLE pesquisando campos com acento basta usar um a função TRANSLATE na coluna e no paramentro conforme exemplo abaixo:
```sql
SELECT * FROM CIDADE WHERE translate(NOME,'âàãáÁÂÀÃéêÉÊíÍóôõÓÔÕüúÜÚÇç','AAAAAAAAEEEEIIOOOOOOUUUUCC') = UPPER('SAO PAULO');

```

No caso acima, busca os dados na base onde os NOMES são: São Paulo, SÃO PAULO, sao paulo, etc.