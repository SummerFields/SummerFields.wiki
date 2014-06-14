**Top Menu :** 
[Home](Site-Home) | 
[Download](Site-Download) | 
[Mod support](Site-Mod-support) | 
[Image](Site-Image) | 
[Vidéo](Site-Vidéo) | 
[FAQ](Site-FAQ) | 
[Signature](Site-Signature) | 
**[Contribute](Site-Contribute)**

## Contribute to Summerfields

You have create a new texture, images, video, you want to propose a change in the Summerfields.

You're at the right place.

- You can [read the existing tickets](https://github.com/CuddleWoozle/SummerFields/issues?state=open), and give your opinion.

- You can offering your contribution with a [ticket by clicking here](https://github.com/CuddleWoozle/SummerFields/issues/new).  
  Add a title and a description, and waited for the opinions of others.

***

## How to make a "pull request"

To start you need to create your fork
Once done, you clone your computer.

To start you need to create your fork  
Once done, you clone in your computer.

```sh
git clone git@github.com:PSEUDO/SummerFields.git
cd SummerFields/
git remote add upstream git@github.com:CuddleWoozle/SummerFields.git
```

For each addition or modification, you must create a branch,  
start by putting you on the release you want to  edit. 

**For 1.7**
```sh
git checkout 1.7 (for the 1.7.x version of Minecraft)
```
**or for snapshot**
```sh
git checkout master (for snapshot)
```
> Branch 1.7 set up to track remote branch 1.7 from origin.  
> Switched to a new branch '1.7'

Now make your new branch.  
If there is a "issue" add the number in the name of branch

```sh
git branch logo_mojang_#5
git checkout logo_mojang_#5
```

Add your change.

```sh
git add *
git commit -m "new logo mojang, issue #5"
git push
```

### go to github website -> New pull request

For 1.7
> base fork : **CuddleWoozle/SummerFields**  
> base : **1.7**  
> head fork : **PSEUDO/SummerFields**  
> compare : **1.7**

or for snapshot
> base fork : **CuddleWoozle/SummerFields**  
> base : **master**  
> head fork : **PSEUDO/SummerFields**  
> compare : **master**

Normally everything is pre-filled.  
Add a title.

**Validate**

***

## Update your fork

Regularly you need to update your fork, to retrieve the change made by other people.

If you have not done, add the original repo.

```sh
git remote add upstream git@github.com:CuddleWoozle/SummerFields.git
```
Then, made ​​the update.

```sh
git fetch upstream
```
And for every "branch" that interests you.

```sh
git checkout master
git merge upstream/master
git checkout 1.7
git merge upstream/1.7
git checkout FTB
git merge upstream/FTB
git checkout addon-model3d
git merge upstream/addon-model3d
git checkout minetest
git merge upstream/minetest
git checkout mod_twilightforest
git merge upstream/mod_twilightforest
```
And push

```sh
git push origin master
git push origin 1.7
git push origin FTB
git push origin addon-model3d
git push origin minetest
git push origin mod-twilightforest
```
Think about it !

