# Calculo3
#include <stdio.h>
#include <math.h>

int main() {
    double a, t, yt, k, tp, yp;

    // 1. Valor inicial y(0) = a
    printf("Digite o valor inicial y(0) = ");
    scanf("%lf", &a);

    // 2. Solicitar outro ponto (t, y(t)) para calcular k
    //    Garantindo que t != 0
    do {
        printf("Digite o valor de t (diferente de 0): ");
        scanf("%lf", &t);
        if(t == 0) printf("Erro: t nao pode ser zero.\n");
    } while(t == 0);

    printf("Digite o valor de y(t): ");
    scanf("%lf", &yt);

    // 3. Garantir que logaritmo seja válido (yt/a > 0)
    if(yt / a <= 0){
        printf("Erro: y(t) / y(0) deve ser positivo.\n");
        return 1;
    }

    //  4. Calcular k da EDO y' = k*y
    k = (1.0 / t) * log(yt / a);
    printf("\nConstante k = %g\n", k);

    // 5. Mostrar a função geral
    printf("Funcao: y(t) = %g * e^(%g * t)\n", a, k);

    // 6. Permitir calcular y(tp) em outro instante
    printf("\nDigite um valor de t' para calcular y(t'): ");
    scanf("%lf", &tp);

    yp = a * exp(k * tp);
    printf("y(%g) = %g\n", tp, yp);

    return 0;
}


#include <stdio.h>
#include <math.h>

int main() {
    double a, p;         // constantes
    double x0, y0;       // condições iniciais
    double x, y, C;      // variáveis de cálculo

    // 1. Entrada dos parâmetros
    printf("Digite o valor de a (em g(x) = e^(a*x)): ");
    scanf("%lf", &a);

    printf("Digite o valor da constante p (em p(x) = p): ");
    scanf("%lf", &p);

    printf("Digite a condicao inicial x0: "); 
    scanf("%lf", &x0);

    printf("Digite a condicao inicial y0: ");
    scanf("%lf", &y0);

    // 2. Determinar a constante C usando a condicao inicial
    C = (y0 - (1.0 / (a + p)) * exp(a * x0)) * exp(p * x0);

    printf("\nSolução geral: y(x) = (1/(a+p)) * e^(a*x) + C * e^(-p*x)\n");
    printf("Constante C encontrada: %lf\n", C);

    // 3. Calcular em outro ponto
    printf("\nDigite o valor de x para calcular y(x): ");
    scanf("%lf", &x);

    y = (1.0 / (a + p)) * exp(a * x) + C * exp(-p * x);

    printf("y(%.2lf) = %lf\n", x, y);

    return 0;
}
