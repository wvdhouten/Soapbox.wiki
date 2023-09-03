# Forking a private clone
You can create a private clone of Soapbox for your own personal website. This will allow you to make your own additions and changes to the Soapbox code, without having to make all of it public. In order to do this you must:

1. [Create an empty, private repository.](https://docs.github.com/en/get-started/quickstart/create-a-repo)
2. Navigate to the folder where you keep your repositories, and create a bare clone of the repo, and mirror it to the new private repository:
```
git clone --bare https://github.com/wvdhouten/soapbox.git
cd soapbox.git
git push --mirror https://github.com/{your-name}/{your-repo}.git
cd ..
rm -rf soapbox.git
```
3. Clone the private repository so you can work on it.
```
git clone https://github.com/{your-name}/{your-repo}.git
cd {your-repo}
```

# Maintaining your private clone
Soapbox will continue to receive updates with bug fixes and new features. In order to get these updates into your private clone, you'll have to:
1. Link the Soapbox repository as the upstream repository.
```
git remote add upstream https://github.com/wvdhouten/soapbox.git
```
2. Pull the updates. (Creates a merge commit. You might have to resolve some issues if there were conflicting changes.)
```
git pull upstream main
```
