# Move-all-zeros-to-en
C
#include <stdio.h>

int main() {
    int arr[] = {0, 1, 9, 8, 4, 0, 0, 2, 7, 0, 6};
    int n = sizeof(arr) / sizeof(arr[0]);
    int count = 0;

    // Move non-zero elements forward
    for (int i = 0; i < n; i++) {
        if (arr[i] != 0) {
            arr[count++] = arr[i];
        }
    }

    // Fill remaining positions with zeros
    while (count < n) {
        arr[count++] = 0;
    }

    printf("Array after moving zeros to end: ");
    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }
    return 0;
}
OUTPUT
Array after moving zeros to end: 1 9 8 4 2 7 6 0 0 0 0
PYTHON
arr = [0, 1, 9, 8, 4, 0, 0, 2, 7, 0, 6]

count = 0  # index for placing non-zero elements

for i in range(len(arr)):
    if arr[i] != 0:
        arr[count] = arr[i]
        count += 1

# Fill the remaining positions with zeros
while count < len(arr):
    arr[count] = 0
    count += 1

print("Array after moving zeros to end:", arr)
OUTPUT
Array after moving zeros to end: [1, 9, 8, 4, 2, 7, 6, 0, 0, 0, 0]


