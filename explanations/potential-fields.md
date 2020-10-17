## Campos Potenciais



### Campo de Ponto (PointField)



- #### Compartamento na simulação

![Potential Field](../images/nfc_simple_point_field.gif)

- #### Visualização do Campo Potencial

![Potential Field](../images/nfc_potential_field.png)

* #### Código

```python
self.field.add_field(
    algorithims.fields.PointField(
        self.match,
        target = (0.75, 0.65),
        radius = 0.05, # 30cm
        decay = lambda x: 1,
        field_limits = [0.75*2 , 0.65*2],
        multiplier = 1.2 # 50 cm/s
    )
)
```

