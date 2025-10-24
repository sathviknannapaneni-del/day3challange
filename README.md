#include <stdio.h>

int main() {
    int units;
    float totalBill = 0.0, meterCharge = 50.0;


    printf("Enter total units consumed: ");
    scanf("%d", &units);


    if (units <= 100) {
        totalBill = units * 3.00;
    }
    else if (units <= 200) {
        totalBill = (100 * 3.00) + ((units - 100) * 4.50);
    }
    else if (units <= 300) {
        totalBill = (100 * 3.00) + (100 * 4.50) + ((units - 200) * 6.00);
    }
    else {
        totalBill = (100 * 3.00) + (100 * 4.50) + (100 * 6.00) + ((units - 300) * 8.00);
    }

    totalBill += meterCharge;

    printf("\nElectricity Bill Summary:\n");
    printf("Units Consumed: %d\n", units);
    printf("Total Bill (including Rs.%.0f meter charge): Rs.%.2f\n", meterCharge, totalBill);

    return 0;
}


