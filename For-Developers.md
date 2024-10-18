# Release Process

> This page describes the process of creating and publishing a new release to Maven. Please follow the instructions below to ensure everything is done correctly.

## Technical details

- We use GitHub Actions to implement the CI/CD process for the SDK for Android. You can find these actions at [Actions](https://github.com/rozetkapay/android-sdk/actions).
- All releases are stored in GitHub at [Releases](https://github.com/rozetkapay/android-sdk/releases). Creating a release also includes building and publishing the Maven artifact.
- For Maven artifact storage, we use GitHub Packages. All available packages can be found here [Packages](https://github.com/orgs/rozetkapay/packages?repo_name=android-sdk).
- Creating a release and publishing a Maven package is fully automated with GitHub Actions. You do not need to run and deploy them manually from your local machine.


## Release workflow

1. Change the `versionName` variable of the SDK library. This parameter is located in the `build.gradle.kts` file in the root of the project. Commit these changes to the repository.

    > ❗**Warning**  
    > You cannot create a release or package with an existing `versionName`, it must be unique. Please follow the common rules of library version naming adopted in the industry. 
    
2. Merge these changes into the `main` branch.

    > 🗒️ **Note**  
    > This step is not strictly required, as a release can be created from any branch if necessary. However, to keep all changes organized and avoid clutter in releases, we recommend always using the `main` branch.
    
3. Go to **GitHub** → **Actions**, select the **Create Release** action in the left panel, and run it (ensure you have selected the correct branch).
   
    <img width="897" alt="Screenshot 2024-10-11 at 15 12 26" src="https://github.com/user-attachments/assets/23284ddb-4988-4ab1-9221-4c4562123c84">
   
4. Wait until the workflow is successfully completed.
    
    <img width="681" alt="Screenshot 2024-10-11 at 15 19 30" src="https://github.com/user-attachments/assets/7e924b8a-724e-444a-9c18-c7ca9f9d7c08">
    
5. That's all 🎉!  
    The new release has been created, and the new package has been published to Maven. You can check them on the appropriate pages of the GitHub repository.