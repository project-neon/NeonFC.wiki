Campos Potenciais

### Parametros:

| Parametro    | Função                                                       |
| ------------ | ------------------------------------------------------------ |
| target       | (x, y) centro do campo potencial, pode ser uma função dinâmica, em metros |
| decay        | Função matemática, preferencialmente deve ter domínio e imagem entre [0, 1] |
| radius       | Raio onde a função decay sera aplicada, em metros            |
| radius_max   | Raio máximo onde o campo ira operar, pode ser nulo, se for nulo o campo funciona com força total em todo o jogo exceto dentro do radius, em metros |
| multiplier   | Velocidade máxima desse comportamento, em m/s                |
| field_limits | Aplica as dimensoes do campo, caso você deseje que a função não funcione fora do campo (por exemplo, dentro dos gols) |

### 