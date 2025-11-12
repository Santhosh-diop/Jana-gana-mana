#include<stdio.h>
#include<stdlib.h>
struct Node
{
    int data;
    struct Node* next;
    
};
struct Node* initializeList()
{
    return NULL; 
}
struct Node* insertAtFront(struct Node* head, int value)
{
    struct Node* newNode=(struct Node*)malloc(sizeof(struct Node));
    newNode -> data = value;
    newNode -> next = head;
    return newNode;
}
struct Node* deleteAtFront(struct Node* head)
{
    if(head==NULL)
    {
        printf("List is empty.Cannot delete\n ");
        return NULL;
    }
    struct Node* temp=head;
    head= head->next;   
    free(temp);
    return head;
}
struct Node* insertAtRear(struct Node* head, int value)
{
    
    struct Node* newNode=(struct Node*)malloc(sizeof(struct Node));
    newNode->data = value;
    newNode->next = NULL;
    
    if( head == NULL)
    {
        return newNode;
    }
    
    struct Node* temp= head;
    while(temp->next!=NULL)
    {
        temp=temp-> next;
    }
    temp->next=newNode;
    return head;
}
    struct Node* deleteAtRear(struct Node* head)
    {
        if(head==NULL)
        {
            printf("List is empty. Cannot delete.\n");
            return NULL;
        }
        if(head->next==NULL)
        {
            free(head);
            return NULL;
        }
        struct Node* temp=head;
        while(temp->next->next!=NULL)
        {
            temp=temp->next;
        }
        free(temp->next);
        temp->next=NULL;
        return head;
    }
    struct Node* insertAtPosition(struct Node* head, int value, int position)
    {
        if(position<1)
        {
            printf("Invalid Position!\n");
            return head;
        }
        struct Node* newNode=(struct Node*)malloc(sizeof(struct Node));
        newNode->data=value;
        newNode->next=NULL;
        if(position==1)
        {
            newNode->next=head;
            return newNode;
        }
        struct Node* temp=head;
        for(int i=1; temp!=NULL&&i<position-1;i++)
        {
            temp=temp->next;
        }
        if(temp==NULL)
        {
            printf("Position out of range\n");
            free(newNode);
            return head;
        }
        newNode->next=temp->next;
        temp->next=newNode;
        return head;
    }
    void printList(struct Node* head)
    {
        struct Node* temp=head;
        while(temp!=NULL)
        {
            printf("%d->",temp->data);
            temp=temp->next;
        }
        printf("NULL\n");
    }
    



int main(){
    struct Node* head=initializeList();
    int choice, value, position;
    while(1){
        printf("\n1.Insert at Front\n");
        printf("\n2.Delete at Front\n");
        printf("\n3.Insert at rear\n");
        printf("\n4.Delete at rear\n");
        printf("\n5.Insert at position\n");
        printf("\n6.Display\n");
        printf("\n7.Exit\n");
        printf("Enter Your Choice:");
        scanf("%d",&choice);
        if(choice==1){
           printf("Enter the value to insert at front: ");
           scanf("%d",&value);
           head=insertAtFront(head,value);
        }
       
        else if(choice==2)
        {
             head=deleteAtFront(head);
        }
        else if(choice==3)
        {
           printf("Enter the value to insert at Rear: ");
           scanf("%d",&value);
           head=insertAtRear(head,value); 
        }
        else if(choice==4)
        {
            head=deleteAtRear(head);
        }
        else if(choice==5)
        {
        printf("Enter position and value: ")  ;
        scanf("%d %d",&position,&value);
         head=insertAtPosition(head,value,position);  
        }
        else if(choice==6)
        {
            printList(head);
        }
        else if(choice==7)
        {
            printf("Exiting...\n");
            break;
        }
        else
        {
            printf("Invalid Choice.Try Again");
        }
        
    }
    
return 0;
    
}
