# 🔢 Verificador de Número Par ou Ímpar

Este é um programa simples desenvolvido em Java que verifica se um número é par ou ímpar.

## 🚀 Como funciona

O programa:

1. Declara uma variável inteira chamada `numero`.
2. Utiliza o operador módulo `%` para verificar o resto da divisão por 2.
3. Se o resto for 0, o número é considerado **par**.
4. Caso contrário, o número é considerado **ímpar**.
5. Exibe o resultado no console.

## 💻 Exemplo do código

```java
public class Main {

    public static void main(String[] args) {
        int numero = 7; 

        if (numero % 2 == 0) {
            System.out.println("O número é par.");
        } else {
            System.out.println("O número é ímpar.");
        }
    }
}
