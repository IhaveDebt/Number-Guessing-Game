#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    srand(time(0));
    int num = rand() % 100 + 1, guess, tries = 0;
    printf("Guess the number (1–100):\n");

    do {
        scanf("%d", &guess);
        tries++;
        if (guess > num) printf("Too high!\n");
        else if (guess < num) printf("Too low!\n");
        else printf("Correct! You guessed it in %d tries.\n", tries);
    } while (guess != num);

    return 0;
}
