/*
 ============================================================================
 Name        : avaliacaoPonto.c
 Author      : 
 Version     :
 Copyright   : Your copyright notice
 Description : Hello World in C, Ansi-style
 ============================================================================
 */

#include <stdio.h>
#include <stdlib.h>

//protótipos

int vogais ();
int inteiro ();
void vetor (int *pVetor);
//double somaVetor (int *pVetor);
double decimal ();
void percDecimal();
void somaVetor (int *pVetor, int *somaVetor);

int main(void) {

	setbuf (stdout, NULL);

	//menu
	int op = 0; //Amanda - inicializar op



	//lopping
	while (op != 4) {

		int *pVetor = (int *) malloc (10 * sizeof (int));

		printf("\n1 - Para exibir a solução da questão 9\n2 - Para exibir a solução da questão 12\n3 - Para exibir a solução da questão 14\n4 - Finalizar o programa");
		fflush (stdin);
		scanf ("%d", &op);


		//validação

		while (op < 1 || op > 4) {

			printf("Opção Inválida. Digite novamente: ");
			fflush (stdin);
			scanf ("%d", &op);

		}



		//primeira opção
		if (op == 1) {

			int qVogais;
			qVogais = vogais();
			printf("As vogais solicitadas são: %i", qVogais);

			//Amanda - exibir o resultdo de qVogais

			//segunda opção
		} else if (op == 2){
			int sVetor = 0;
			vetor (pVetor);
			somaVetor(pVetor, &sVetor);
			printf("Soma dos números existentes: %d", sVetor);


			//terceira opção

		}else if (op == 3){


			double num;
			percDecimal(&num);
			printf("Aumento de salário: %lf", num);


		}

	}
	return 0;
}

int vogais () { //Amanda - n‹o precisa receber um vetor int como par‰metro.

	int i;
	int quant = 0;
	char str1 [20];

	printf("Digite a String desejada: ");
	fflush (stdin);
	gets(str1);


	for ( i= 0; str1[i] != '\0'; i++) { //Amanda - para no \0

		if (str1[i] == 'A' || str1[i] == 'E' || str1[i] == 'I' || str1[i] == 'O' || str1[i] == 'U') {
			quant ++;

		}

	}

	return quant;

}

int inteiro (){

	int num;
	printf ("Digite um número entre inteiro entre 1 e 100: ");
	fflush (stdin);
	scanf ("%d", &num);

	while (num < 1 || num > 100){

		printf ("Número inválido. Digite novamente: ");
		fflush (stdin);
		scanf ("%d", &num);
	}

	return num;
}

void vetor (int *pVetor) {

	int i;
	for (i = 0; i < 10; i++) {
		*pVetor = inteiro();
		pVetor++;

	}

}

void somaVetor (int *pVetor, int *somaVetor) { //Amanda - aux deve ser um ponteiro, passado por par‰metro.
	int i;
	for (i = 0; i < 10; i++) {
		*somaVetor += pVetor[i];

	}


}

double decimal (){ //Amanda - retornar um double1


	double num;
	fflush (stdin);
	scanf ("%lf", &num);

	while (num <= 0){ //Amanda - <=

		printf ("Número inválido. Digite novamente: ");
		fflush (stdin);
		scanf ("%lf", &num);

	}

	return num;

}

void percDecimal(double *num) {

	*num = 0;
	double ant, novo;
	printf ("Digite o salário antigo: ");
	fflush (stdin);
	ant = decimal ();
	printf ("Digite o novo salário: ");
	fflush (stdin);
	novo = decimal ();

	*num = ((novo/ant)*100)-100;





}
