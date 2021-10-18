Classe: `org.jabref.model.entry.field.SpecialFieldValue`  
Método: `static getRating()`

## Tabela de Decisões

| Decisão | Condição | Situação para True | Situação para False |
| :-------: |:-------:| :-------:| :-------:|
| 2 | rating >= 1 | rating >= 1 | rating < 0 |
| 2 | rating <= 5 | rating <= 5 | rating > 5 |

## Casos de teste

| Test case | Input | Expected Output |
| :-------: |:-------:| :-------:|
| 1 | rating == 0 | 0is not a valid ranking |
| 2 | 1 <= rating <= 5 | rank* |
| 2 | rating == 6 | 6is not a valid ranking |
| 2 | rating > 6 | *is not a valid ranking |

​* ​= número escolhido no input




