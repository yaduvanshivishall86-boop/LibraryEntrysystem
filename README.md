# LibraryEntrysystem
 A library entry system to entry books details , and calculate the price of all the books
code
#include<stdio.h>
struct library{
    char name[100];
    char id[15];
    int edition;
    float price;
};
void bookDetails(struct library lib[] , int n);
int main(){
    int n;
    printf("enter the number of books : ");
    scanf("%d",&n);
    struct library libs[n];
    bookDetails(libs,n);
    for(int i=0 ; i<n ; i++){
        printf("Book details %d\n",i+1);
        printf("Book Name :%s\n Book Id : %s\n edition : %d\n price : %.2f",libs[i].name , libs[i].id libs[i].edition , libs[i].price);
    }
    printf("\n");
    printf("\n");
float total_price=0;
    for(int i=0 ; i<n ; i++){ 
      total_price +=libs[i].price;
    }
    printf("The total price of the books is %f\n",total_price);
    return 0;
}
void bookDetails( struct library libs[] , int n){
    for(int i=0 ; i<n ; i++){
        printf("\n Enter book details %d \n",i+1);
        printf("enter book Name : ");
        scanf(" %[^\n]",libs[i].name);
        printf("enter book ID : ");
        scanf( "%s",libs[i].id);
        printf("Enter book Edition : ");
        scanf( "%d",&libs[i].edition);
        printf("enter book price : ");
        scanf( "%f",&libs[i].price);
    }
    printf("\n");
}

