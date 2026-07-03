#include<stdio.h>
int main()
{
	int choice;
	printf("Welcome to the Beverge Menu: \n");
	printf("1. Tea: \n");
	printf("2. Coffee: \n");
	printf("3. Lassi: \n");
	printf("Enter your choice 1, 2, 3: ");
	scanf("%d", &choice);
	
	if (choice == 1 )
 {
		printf("\n You selected Tea! \n" );
		printf("Variations of Tea: \n" );
		printf("Masala chai \n" );
		printf("Ginger Tea \n" );
		printf("Tulsi Tea \n" );
		printf("Enter your choice 1, 2, 3: ");
		scanf("%d", &choice);
{		
		if (choice == 1)
{
			printf("\n You have selected masala tea.\n");
			exit();
}
		if (choice == 2)
{
			printf("\n You have selected Ginger Tea.\n");
			exit();
		}
		if(choice == 3)
			printf("\n You have selected Tulsi Tea.\n");
			exit();
		}
	}
	
	if (choice == 2) 
{
		printf("\n You have selected Coffee\n");
		printf("Variations of Coffee:\n");
		printf("1. Filter Coffee\n");
		printf("2. Espresso\n");
		printf("3. Cold Brew\n");
		printf("Enter your choice 1, 2, 3: ");
		scanf("%d", &choice);
		
		if (choice == 1)
{
			printf("You have selected Filter Coffee.\n");
			exit();
		}
		if (choice == 2)
{
			printf("You have selected Espresso.\n");
			exit();
		}
		if (choice == 3)
{
			printf("You have selected Cold Brew.\n");
			exit();
		}
	}	
	if (choice == 3)
 {
		printf("\nYou have selected Lassi\n");
		printf("Variations of lassi:\n");
		printf("1. Sweet Lassi\n");
		printf("2. Salted Lassi\n");
		printf("3. Mint Lassi\n");
		printf("Enter your choice (1/2/3):");
		scanf("%d", &choice);
		if (choice == 1)
{
			printf("You have selected sweet Lassi.\n");
			exit();
		}
		if (choice == 2)
{
			printf("You have selected Salted Lassi.\n");
			exit();
		}
		if (choice == 3)
{
			printf("You have selected Mint Lassi.\n");
			exit();
   return 0;
		}
	}
}
