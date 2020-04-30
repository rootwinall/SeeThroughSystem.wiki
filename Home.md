# How it work ?
> ![](https://i.imgur.com/63S35c6.png)

The plugin use masked material and a material function to create a SeeThrough circle with low opacity.
To achive this you need to add the **MF_SeeThroughFunction** Function to your materials. (See [Materials-Functions](https://github.com/rootwinall/SeeThroughSystem/wiki#materials-functions) ).

And create a masked version of your opaque material (Can be done automaticly with **CanBeMasked**  Component).
The **SeeThroughSystemManager** component will detect the concerned meshes that need to be put in masked, and the **CanBeMasked** component will handle self masked.

# How to use :


See Preview Video here :
 
See Tutorial video here : 

Class list : 

## SeeThroughSystemManager
![](https://i.imgur.com/l2oRbL2.png)

_Parent class_ : Actor Component.

> This component must be present once in the level. You can add it on the GameState, on the actor of your camera or on the PlayerController.

> This component takes care of listing the actors to be seen and hide the obstacles meshes.

 | Variable | Documentation | 
 | -------- | ------------- |
 | **Players Must Be Seen** ![](https://i.imgur.com/l4627Wk.png) | The component will automaticly search for PlayerController pawn at activation | 
 | **Auto Activate** ![](https://i.imgur.com/fhrxsjz.png) | Auto activate itself after a short delay See : **DelayBeforeAutoActivate** | 
 | **Collision Types** ![](https://i.imgur.com/haHPRkI.png) | Collisions types to detect obstacles with Capsules Traces | 
 | **Use Camera Chanel Collision** ![](https://i.imgur.com/cq7dhmD.png) | /!\ Careful /!\ Will use MultiCapsuleTraceByChannel can cause bug if there are multiple obstacles.|
| **Location Effect Offset** ![](https://i.imgur.com/H5QgqWG.png) | **Advenced**, Example : Can be use to offset opacity offset on the head of player character | 
 | **Trace Capsule Radius Add** ![](https://i.imgur.com/TspF4kA.png) | **Advenced**, Add to radius trace capsule (Prevent too late fade opacity when moving) | 
|**Trace complex**  . . . . . . . ![](https://i.imgur.com/julBxty.png)| Use Complex collision |
 | **Min Alpha when hide** ![](https://i.imgur.com/dSRJIAH.png) | **Advenced**, Minimum opacity clamp send to material parameter | 
 | **Use Fade Opacity ?** ![](https://i.imgur.com/5rwlDdN.png) | Smooth opacity transition over time. Disable it to gain performance. | 
 | **Fade out Speed** ![](https://i.imgur.com/syUhrhJ.png) | If UseFadeOpacity? true, will be use to put opacity to default value. | 
 | **Fade In Speed** ![](https://i.imgur.com/qH8mpuP.png) | If UseFadeOpacity? true, will be use to put opacity to **MinAlphaWhenHide** value. | 
 | **Delay Before Auto Activate** ![](https://i.imgur.com/ChDe45F.png) | Delay before auto-activate in seconds.| 


 | Functions| Documentation | 
 | -------- | ------------- |
 | **Set Camera To Use** . . . ![](https://i.imgur.com/TiWNHWA.png) | Set the camera to use for trace direction. | 
 | **AddActorMustBeSeen** ![](https://i.imgur.com/ZdiugZS.png) | Add actor that must be seen. | 
 | **RemoveActorMustBeSeen** ![](https://i.imgur.com/RpbJzHV.png) | Remove actor that must be seen. | 



## CanBeMasked
![](https://i.imgur.com/yeYOUJT.png)

_Parent class_ : Actor Component.

> Add this component to all actor who have potential obstacle mesh. It manage materials list and masked version of that list.

> You can add to multiple actors in one time with **Set Selection CanBeMasked Utility** :
![](https://i.imgur.com/egMhp9i.png)

 | Event | Documentation | 
 | -------- | ------------- |
 | **Refresh All Actors with CanBeMasked** ![](https://i.imgur.com/QHsvsa1.png) | **Call in Editor Event** Search all Actor in the level who have CanBeMasked component and refresh their material list.| 
 | ![](https://i.imgur.com/ybjGjoN.png) | **Call in Editor Event** Refresh material list.| 

 | Variable | Documentation | 
 | -------- | ------------- |
 | **Suffix Masked asset name** ![](https://i.imgur.com/jwbSCxG.png) | Suffixe to add to the current path name material to find the masked version.| 
 | **Notify Not Found Materials** ![](https://i.imgur.com/kTc6gPU.png) | Notify with print missing masked version file | 
 | **Auto Create Missing Masked Instance** ![](https://i.imgur.com/30YRd7V.png) | Auto create Masked material asset version if it missing | 
 | **Lists of materials, Default and masked version** ![](https://i.imgur.com/QFyLy0v.png) |Auto generated, but editable after generation| 


 | Functions| Documentation | 
 | -------- | ------------- |
 | **Set Masked Version** . . . ![](https://i.imgur.com/yCK8cnp.png) | Change materials from default to masked or from masked to default. | 

## MPC_SeeThroughSystemParams
![](https://i.imgur.com/11y4uK4.png)

_Parameter collection for materials_

 | Parameters | Documentation | 
 | -------- | ------------- |
 | ![](https://i.imgur.com/7Mez4IT.png) | [ 0,1 : 0,7 ]   Sphere mask on Difference between Pixel direction to camera and center of effect direction to camera | 
 | ![](https://i.imgur.com/YK7WWTf.png) | Masked Dither opacity [ 0 - 2 ] | 

**Masked Dither opacity Example :**
![](https://i.imgur.com/YcHpRkc.png)

## Materials Functions

**MF_SeeThroughFunction**

![](https://i.imgur.com/wHrWxc0.png)

> If you use opacity in the material you can use the Opacity input to cumulate with the SeeThrough effect.

**MF_SeeThroughWithOpacityMaskFunction**

![](https://i.imgur.com/ufAVqDw.png)

> Same but with Opacity mask option.

**MF_SeeThroughAttributesFunction**

![](https://i.imgur.com/9ivaCEr.png)

> Same with material Attributes.