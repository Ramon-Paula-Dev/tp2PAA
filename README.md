# Graph Optimization Algorithms

Trabalho acadêmico em C que modela cidades e conexões por matriz de adjacência e compara uma abordagem de programação dinâmica/modular com uma heurística, sujeitas a restrições de peso e distância.

## Compilar e executar

Em Linux, com GCC e Make:

```sh
make
./tp2 -i entrada.txt
```

Escolha 0 para o método de programação modular ou 1 para heurística. O resultado é gravado em `saida.txt`. Execute em uma cópia de trabalho para preservar a saída original. A compilação local foi verificada; a execução e os resultados ainda requerem validação.

## Arquivos principais

- [Entrada e seleção de método](main.c)
- [Grafo](matAdj.c)
- [Programação modular](progMod.c)
- [Heurística](heuristica.c)

