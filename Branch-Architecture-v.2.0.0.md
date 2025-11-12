The branching design our project will have is as follows:
<img width="1277" height="577" alt="image" src="https://github.com/user-attachments/assets/ddf4707f-68c0-4e04-9513-49c311af5291" />

We have a **master** branch from which a **release** branch will be deployed. This **release** branch will be the responsible for allocating the alpha and beta releases, also deploying the final release into the **main** branch when the project reaches its completion. From this **master** branch, we will have two branches: **client** and **server**. In each of these we will deploy different components, labeled **client/componentName** for the client side and ""server/componentName"" for the server side.
When all iterations are implemented, we will merge both the **client** and **server** branches into the release branch. Then we will do a commit for the alpha release, then for the beta release, and finally we will merge into the main with a final release commit.

***

In terms of _standarization_, we will have a standard naming model for the individual commits inside the corresponding team branches. For each distinct iteration N we will have 5 main commits: componentName_R (Requirements), componentName_A (Analysis), componentName_D (Design), componentName_I (Integration) and componentName_T (Testing). If we need to make more tests regarding a specific iteration, this will be done right after the componentName_T commit. Then we will merge these component branches into the corresponding client and server branches as the project develops.