# Quick Start with The Singularity:
Here's how to get started with developing using the singularity!

***

## Installation into Unity 
Head to the **releases** section and grab the latest one.  
![](https://media.discordapp.net/attachments/1014992969494974607/1061014019055566948/image.png)  
Download the .unitypackage file.  
![](https://media.discordapp.net/attachments/1014992969494974607/1061014215797776504/image.png)  
Import it into your Unity Editor project by going to **Assets > Import Package > Custom Package..**
![](https://cdn.discordapp.com/attachments/1014992969494974607/1061003309126799390/image.png)

***

## Adding the SingularityManager
Create a new empty GameObject in your Hierarchy.  
![](https://media.discordapp.net/attachments/1014992969494974607/1061018584534503435/image.png)      
Name this GameObject "SingularityManager".  
![](https://media.discordapp.net/attachments/1014992969494974607/1061018860393869422/image.png)    
Add the "Singularity Manager" component into your SingularityManager GameObject.  
![](https://media.discordapp.net/attachments/1014992969494974607/1061019173972623440/image.png)  

This [`SingularityManager` Component](https://github.com/VRatMIT/TheSingularity-Unity/wiki/SingularityManager-Component) has three UnityEvents that you can connect to corresponding methods in your own Unity scripts, for `onConnected()`, `onMessageRecieved(string message)`, and `onError(string errorMessage)`.

