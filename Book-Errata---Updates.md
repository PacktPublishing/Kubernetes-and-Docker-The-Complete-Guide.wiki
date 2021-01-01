## Book Errata:  
  
### Chapter 3  
**Page 81 - Deleting a cluster**  
The KinD delete cluster command is missing a dash on the name option, the correct command is:  
  
     > kind delete cluster --name <cluster name> 
  
### Chapter 4  
**Page 118 - Cluster Commands Table**  
The book was created using Kubernetes 1.18, in Kubernetes 1.19 the **-restart** option has been deprecated and no longer works.   We are adding this to the Wiki to inform readers about the update in 1.19.   More updates will be noted on this Wiki page as Kubernetes versions change / deprecate objects or API calls.  Thanks to Walter Lee for pointing this note out to us.

