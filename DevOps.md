This project is released to Github Pages: https://derekji.github.io/ngtetris

## Pipeline
The pipeline [.github/workflows/devops.yml](https://github.com/DerekJi/ngtetris/blob/master/.github/workflows/deploy.yml) has 3 steps
* Checkout from `master` branch
* Build & test
   * Linting is required
   * All test cases must pass
* Deployment

## Github Settings

* Ensure the branch `gh-pages` exists
* Ensure the code repository `{username}.github.io` exists and is set as `public`
* Settings -> Pages
https://github.com/DerekJi/ngtetris/settings/pages
![image](https://user-images.githubusercontent.com/33775203/193946630-9c876af2-0751-450e-aa02-4acbd5be4943.png)

