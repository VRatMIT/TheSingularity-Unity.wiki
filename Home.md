# Quick Start with The Singularity:
Here's how to get started with developing using the singularity!

**These steps are dropdowns that contain images. Just click the little triangle on the left.**

***

## Installation into Unity 
<details>
<summary> Head to the <b>releases</b> section of this repo and grab the latest one. </summary>
<br>  

![](https://media.discordapp.net/attachments/1014992969494974607/1061014019055566948/image.png)  
</details>
<details>
<summary>Download the .unitypackage file.</summary>  
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061014215797776504/image.png) 
</details>

<details>
<summary> Import it into your Unity Editor project by going to <b>Assets > Import Package > Custom Package..</b>  </summary>
<br>

![](https://cdn.discordapp.com/attachments/1014992969494974607/1061003309126799390/image.png)
</details>
 
***

## Adding the SingularityManager
<details>
<summary> Create a new empty GameObject in your Hierarchy.  </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061018584534503435/image.png)      
</details>

<details>
<summary> Name this GameObject "SingularityManager".   </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061018860393869422/image.png)  
</details>

<details>
<summary> Add the "Singularity Manager" component into your SingularityManager GameObject.   </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061019173972623440/image.png)  
![](https://media.discordapp.net/attachments/1014992969494974607/1061025395442470973/image.png)  
</details>
  
This [`SingularityManager` Component](https://github.com/VRatMIT/TheSingularity-Unity/wiki/SingularityManager-Component) has three UnityEvents that you can connect to corresponding methods in your own Unity scripts, for `onConnected()`, `onMessageRecieved(string message)`, and `onError(string errorMessage)`.

***
## Referencing the SingularityManager from your script
<details>
<summary> Create a new empty GameObject in your hierarchy to put the script in. I'm going to call mine ExampleCommunicator. </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061027678859317348/image.png)  
</details>
   
<details>
<summary> Under this GameObject, add a component and make it a new script. And start editing it.   </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061028155466457108/image.png)
![](https://media.discordapp.net/attachments/1014992969494974607/1061028762159951942/image.png)
</details>



Now, under the class definition for your MonoBehavior script, add the line:
```C#
    using Sngty;
```
At the top of your file, to use the `Sngty` (singularity) namespace. Alternatively you can use `Syngty.SingularityManager` etc if you don't want to conflict with another namespace.

In the class definition for your script, add the line
```C#
    public SingularityManager mySingularityManager;
```

<details>
<summary> This will add a field to your script under the inspector by which you can set the value by dragging your SingularityManager gameObject into that field. </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061035792878817290/image.png)
</details>

Now to call the methods of the SingularityManager, you just have to reference that `mySingularityManager` variable that you declared. (Or call it whatever you want, I'm not your boss.)   
[See the reference page for the `SingularityManager` component to look at what its methods are if you'd like.](https://github.com/VRatMIT/TheSingularity-Unity/wiki/SingularityManager-Component)

