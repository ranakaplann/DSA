#include <stdio.h>


void bubbleSort(int array[], int n);
void swap(int *a, int *b);


int main(void) {
    int myArray[5];
    printf("Enter 6 array elements: ");
    scanf("%d %d %d %d %d %d", &myArray[0],&myArray[1],&myArray[2],&myArray[3],&myArray[4],&myArray[5]);

    int size = sizeof(myArray) / sizeof(int);

    bubbleSort(myArray, size);
    for (int i = 0; i < size; i++) {
        printf("%d ", myArray[i]);
    }
    return 0;
}


void bubbleSort(int array[], int n) {
    int i, j;
    for (i =0; i <n-1; i++) {
        for (j=0; j<n-i-1; j++ ) {
            if (array[j] > array[j+1]) {
                swap(&array[j], &array[j+1]);
            }
        }
    }

}

void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}
