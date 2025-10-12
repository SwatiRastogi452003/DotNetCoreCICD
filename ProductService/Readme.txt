4-Oct-25

Steps 1
    What is azure Web app?
    Can you tell me the steps, how to deploy any application on azure?
    1)Powershell
    2)Azure CLI (az)
    3)Publish

publish command [dotnet project]--> dotnet publish -c Release -o ./publish

  zip command [powershell]--> Compress-Archive -Path "D:\SandeepSirTraining\CICD\ProductService\Publish\*" -DestinationPath "D:\SandeepSirTraining\CICD\ProductService\publish.zip"

    az webapp deployment source config-zip \
   --resource-group AzureResourceClass \
  --name CICDWebapp \
  --src "D:\SandeepSirTraining\CICD\ProductService\publish.zip"

azure cli deploy command [powershell]--> az webapp deploy --name CICDWebapp --resource-group AzureResourceClass --src-path D:\SandeepSirTraining\CICD\ProductService\publish.zip --type zip

-------------------------------------------------------------------------------------

7 Oct-25

Why Azure Deveops?

1) Now finally using 3 command without vs2022, not azure tools . We can deploy on azure webapp
2) if we change anything in a program , we have to follow again 3 steps.**

publish command [dotnet project]--> dotnet publish -c Release -o ./publish
zip command [powershell]--> Compress-Archive -Path "D:\SandeepSirTraining\CICD\ProductService\Publish\*" -DestinationPath "D:\SandeepSirTraining\CICD\ProductService\publish.zip"
azure cli deploy command [powershell]--> az webapp deploy --name CICDWebapp --resource-group AzureResourceClass --src-path D:\SandeepSirTraining\CICD\ProductService\publish.zip --type zip

3)Why not we can automate the process so that if we can change anything in the
 program  the azure devops pipeline, can automate the process for build and release.
 

--------------------------------------------------------------------------------------------------------------------
12-Oct-25

Now there are 2 ways to deploy azure devops CICD
  1)using YAML (strongly recommended for project) [Starter Pipeline]
  2)using Classic Editor (For fundamental and interview)
Introduction to CI [Continous Integration]
Dotnet core .. sent to github.. pipeline ..azure devops.. classic editor ..(Agent,restore,build,test,artifacts)

echo "# SwatiCICD" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/SwatiRastogi452003/SwatiCICD.git
git push -u origin main

…or push an existing repository from the command line
git remote add origin https://github.com/SwatiRastogi452003/SwatiCICD.git
git branch -M main
git push -u origin main


git remote add origin https://github.com/SwatiRastogi452003/DotNetCoreCICD.git





 