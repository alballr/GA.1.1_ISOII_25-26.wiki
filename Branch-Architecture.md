The branching design our project will have is as follows:
<img width="1418" height="736" alt="image" src="https://github.com/user-attachments/assets/f7a7d059-3aca-420a-b3ec-5fe427f72184" />

We have a **main** branch from which a **release** branch will be deployed. This **release** branch will be the responsible for allocating the alpha and beta releases, also deploying the final release into the **main** branch when the project reaches its completion. From this **release** branch, we will have two branches: **develop/client** and **develop/server**. In each of these we will deploy three feature branches, each corresponding to a color. This color states the team that works on that branch:
- **Green: Hiba and Kobry**
- **Yellow: Alicia and Álvaro**
- **Red: Lucía and Irem**

On the **develop/client** side we will have **feature/green_client**, **feature/yellow_client** and **feature/red_client**. In each of these branches we will make different commits corresponding to the Requirements, Analysis, Design, Integration and Testing of the different iterations each team will be doing. The same logic applies to the **develop/server** side. This way, we achieve a parallel work. All iterations of each corresponding team will be developed in the assigned team's branch. When all iterations are implemented, we will merge both the **develop/client** and **develop/server** branches into the release branch. Then we will do a commit for the alpha release, then for the beta release, and finally we will merge into the main with a final release commit.

***

In terms of _standarization_, we will have a standard naming model for the individual commits inside the corresponding team branches. For each different iteration N we will have 5 main commits: itN_R (Requirements), itN_A (Analysis), itN_D (Design), itN_I (Integration) and itN_T (Testing). If we need to make more tests regarding a specific iteration, this will be done right after the itN_T commit. Then a different iteration will be implemented in that same branch with itN+1_R and so on.