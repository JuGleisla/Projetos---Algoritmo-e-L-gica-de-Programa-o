# Projetos---Algoritmo-e-L-gica-de-Programa-o
Repositório para armazenar meus exercícios de lógica e algoritmos do curso de Engenharia Elétrica.


/*Atividade da Segunda/Terceira Unidade
Disciplina: Algoritmos e Logica de Programacao
Problema 3: Elaborar um programa em C para simular o movimento do robô, sob as condições iniciais apresentadas. Os dados obtidos da simulação serão exibidos em tela e gravados em um arquivo com extensão .txt. 
Alunas: Jucélia Gleisla de Lima Costa e Juliana Macedo Alves da Silva Araujo.*/

#include <stdio.h>
#include <math.h>

// Definição das constantes do problema
#define A 2.0
#define B 1.0
#define W0 0.5
#define delta_t 0.025
#define temp_final 10.0
#define M_PI 3.14159265358979323846

int main() {
    
    // Definição das variáveis de estado do robô
    double X=0.0, Y=0.0, theta=0.0, t=0.0, v=0.0, w=0.0;

    // Abertura do arquivo para escrita 
    FILE *arquiv_robo = fopen("trajet_robo.txt", "w");
    
    // Verificar abertura do arquivo "trajet_robo.txt e, em caso de erro, ele é encerrado"
    if (arquiv_robo == NULL) {
        printf("Erro ao abrir arquivo!\n");
        return 1; // Indica que houve uma falha ao abrir o arquivo
    }

    // Escrevendo o cabeçalho do arquivo
    fprintf(arquiv_robo,"Tempo(s)\tVel.Linear(m/s)\tVel.Angular(rad/s)\tPos.X(m)\tPos.Y(m)\tOrientacao(rad)\n");
    

    // Exibe os resultados obtidos na tela com a formatação da largura desejada para cada coluna
    printf ("\t\t\tSimulação do movimento do robô:\n\n");
    printf("\n%-10s %-12s %-14s %-12s %-12s %-12s\n","Tempo(s)", "Vel.Linear", "Vel.Angular", "Pos.X(m)", "Pos.Y(m)", "Orientação");
    printf("============================================================================\n"); // Linha de separação para facilitar a leitura dos dados pelo usuário
    

    while (t < temp_final) {
        // Calcula velocidade linear e angular no tempo t
        double sin_term = sin(W0 * t);
        double cos_term = cos(W0 * t);
        double denominador = A*A * sin_term*sin_term + B*B * cos_term*cos_term;

        v = W0 * sqrt(denominador);
        w = (A * B * W0 * W0) / denominador;

        // Armazena valores antigos para o cálculo da nova posição e orientação do robô
        double X_ant = X;
        double Y_ant = Y;
        double theta_ant = theta;

            // Atualiza a pose (posição e orientação) do robô
            if (fabs(w) > 1e-6) {  // Evita divisão por zero
                X = X_ant - (v/w)*sin(theta_ant) + (v/w)*sin(theta_ant + w*delta_t);
                Y = Y_ant + (v/w)*cos(theta_ant) - (v/w)*cos(theta_ant + w*delta_t);
            } else {
                // Caso w ≈ 0 (movimento retilíneo)
                X = X_ant+ v * delta_t * cos(theta_ant);
                Y = Y_ant + v * delta_t * sin(theta_ant);
            }
            theta = theta_ant + w * delta_t;

            // Normaliza theta para o intervalo [-π, π]
            while (theta > M_PI) theta -= 2*M_PI;
            while (theta < -M_PI) theta += 2*M_PI;

            // Exibe resultados na tela com formatação
            printf("%-10.4f %-13.7f %-13.6f %-12.7f %-12.7f %-12.7f\n", t, v, w, X, Y, theta);

            // Armazena resultados no arquivo
            fprintf(arquiv_robo,"%.6f\t%.6f\t%.6f\t%.6f\t%.6f\t%.6f\n", 
                    t, v, w, X, Y, theta);

            // Incrementa o tempo
            t += delta_t;
        }

        // Fecha arquivo
        fclose(arquiv_robo);
        printf("\nSimulação concluída. Resultados salvos em 'trajet_robo.txt'\n");
    return 0;
}

