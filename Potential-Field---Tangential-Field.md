Campos Potenciais

### Parametros:

| Parametro    | Função                                                       |
| ------------ | ------------------------------------------------------------ |
| target       | (x, y) centro do campo potencial, pode ser uma função dinâmica, em metros |
| decay        | Função matemática, preferencialmente deve ter domínio e imagem entre [0, 1] |
| radius       | Raio onde o robos devera orbitar, em m/s                     |
| radius_max   | Raio máximo onde o campo ira operar, deve ser igual ou maios que radius |
| multiplier   | Velocidade máxima desse comportamento, em m/s                |
| field_limits | Aplica as dimensoes do campo, caso você deseje que a função não funcione fora do campo (por exemplo, dentro dos gols) |
| clockwise    | Define se o comportamento sera horario ou anti-horario, ```true``` para horario |
| K            | Constante de amortecimento da função tangencial, se deixar como nulo, será atribuído o valor padrão de 1/25000 |

### Campo Tangencial (TangentialField)

* #### Comportamento na simulação

  ![Tangential Field](images/nfc_tangential_field.gif)

* #### Visualização do Campo Potencial

  ![Tangential Field](images/nfc_tangential_field.png)

* #### Código

```Python
self.field.add_field(
    algorithims.fields.TangentialField(
        self.match,
        target=(0.75, 0.65),
        radius = 0.20,
        radius_max = 1,
        clockwise = False,
        decay=lambda x: 1,
        field_limits = [0.75* 2 , 0.65*2],
        multiplier = 0.5
    )
)
```

