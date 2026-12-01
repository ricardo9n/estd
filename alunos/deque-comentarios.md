1. _altera_tamanho() não é utilizada
   - O método existe, mas add_first() e add_last() nunca verificam se o deque está cheio.
   - Ao inserir o 6º elemento, _tamanho passa de 5, embora o array tenha apenas 5 posições.
   - Portanto, a implementação precisa decidir: aumentar a capacidade usando _altera_tamanho() ou rejeitar a inserção.

2. _inicio e _final ficam inconsistentes quando o deque fica vazio
   - Ao remover o último elemento, as duas variáveis precisam voltar a uma situação consistente.
   - Na implementação atual, remove_last() pode deixar _final apontando para uma posição diferente de _inicio.
   - Ao inserir novamente, first() e last() podem então apontar para posições diferentes, embora exista apenas um elemento.
