Welcome to the DSAProject wiki!
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
struct Takeorder
{
	char userid[30];
	char order[20];
};
int match(char name[], FILE *fp)
{
    char line[100];
    int count=0;
    while(fgets(line,sizeof(line),fp))
    {
        int m=strlen(name);
    int n=strlen(line);
    int lps[m];
     construct_lps(name,lps,m);
    int i=0;
    int j=0;
    while(i<n)
    {
        if(line[i]==name[j])
        {
            i++;
            j++;
        }
        if(j==m)
        {
            count++;
            j=lps[j-1];
        }
        else if(line[i]!=name[j])
        {
            if(j!=0)
                j=lps[j-1];

            else
                i++;
        }
    }
    }
 return count;
}
void construct_lps(char pat[],int lps[],int m)
{
    lps[0]=0;
    int i=1;
    int len=0;

    while(i<m)
    {
        if(pat[i]==pat[len])
        {
            len++;
            lps[i]=len;
            i++;
        }
        else
        {
            if(len==0)
            {
                lps[i]=0;
                i++;
            }
            else
            {
                len=lps[len-1];
            }
        }
    }
}
int main()
{
    FILE *fp;
    char o, name[30];
    int i,choice;
    printf("Welcome to the best pizza place in town!\nIs this the first time you're ordering from us? Enter Y for yes and N for no :)\n");
    scanf("%c", &o);
    struct Takeorder *take=(struct Takeorder*)malloc(sizeof(struct Takeorder));
    if(o=='Y')
    {
        fp=fopen("D:\\FileOfDsaProject.txt", "a");
        printf("Enter your name:");
        scanf("%s", &name);
        if(fp==NULL)
            printf("Error!");
        int m=match(name,fp);
        sprintf(take->userid,"%d",m+1);
        strcat(name,take->userid);
        fclose(fp);
        fp=fopen("D:\\FileOfDsaProject.txt","a");
        fprintf(fp,name);
        printf("your new userid is %s",name);
        i=0;
        while(choice!=2)
        {
            printf("Enter 1 to place order and 2 to exit\n");
            scanf("%d", &choice);
            switch(choice)
            {
                case 1:printf("Menu:Enter 1,2,3 Margherita, coffee, sprite");
                       scanf("%s", &take->order[i]);
                       i++;
                       take->order[i]=' ';
                       i++;
                       break;
                case 2:break;
                default:break;
            }
        }
        fprintf(fp, "%s %s", take->userid, take->order);
        printf("Successful");
    }
    else
    {
    	printf("please enter you username:\n");
        scanf("%s",name);
        fp=fopen("D:\\FileOfDsaProject.txt","a");
        fprintf(fp,name);
        printf("your entered username is:%s\n",name);
        i=0;
         while(choice!=2)
        {
            printf("Enter 1 to place order and 2 to exit\n");
            scanf("%d", &choice);
            switch(choice)
            {
                case 1:printf("Menu:Enter 1,2,3 Margherita, coffee, sprite");
                       scanf("%c", &take->order[i]);
                       i++;
                       take->order[i]=' ';
                       i++;
                       break;
                case 2:break;
                default:break;
            }
        }
        fprintf(fp, "%s %s", take->userid, take->order);
        printf("Successful");
	}
}