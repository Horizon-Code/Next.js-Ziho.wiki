> ## ESLint
`yarn add eslint -D #or npm install eslint -D`

`npx eslint --init`

check the dependency is installed in the package.json:

![image](https://user-images.githubusercontent.com/78100436/177155294-92c8bcf2-5d45-4843-80aa-b9e924664837.png)

install the vscode extension

![image](https://user-images.githubusercontent.com/78100436/177155945-1ae160a7-b906-40c5-9359-18d0ab0e16de.png)

Check all errors with:

`npx eslint .`

Fix as many errors as posible with:

`npx eslint . --fix`

Configure the rules in eslintrc.js:

![image](https://user-images.githubusercontent.com/78100436/177157281-9c693ff5-28e1-4dc5-ae0f-b30d68544c49.png)

In the example we are deactivating some rules. 
Rules can take 3 different status : 'on','off' and 'warning' 


* This rule is going to deactivate all linter formatting rules that are gonna cause conflict with the prettier   :
`yarn add eslint-config-prettier -D`
after install it we add it at the end

![image](https://user-images.githubusercontent.com/78100436/177193173-8f6788bc-6929-4c68-a20e-4bd589f9d062.png)




***
> ## Prettier
`yarn add prettier`

Add the .prettierignore folder with `.next` as a value, that will ignore the next folder, in order to not check it all the time we want to check errors with `npm prettier . --check`.
After the check we can fix the errors with `npm prettier . --write` or npm prettier --write .   one of those xD
Prettier is already working now, but, let's go one step farther and configure it cleaner. 
For that we go to Prettier extension in vscode and install it

![image](https://user-images.githubusercontent.com/78100436/177150748-25ae1607-b8c1-4418-914a-061ec95c6990.png)


Make sure the version with more downloads is installed!

###  configuration
* settings.json:
```
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "[javascript]": {
        //"editor.defaultFormater" : "vscode.typescript-language-features",
        "editor.defaultFormater" : "esbenp.prettier-vscode",
        "editor.formatOnSave": true
    },
```

* .prettierrc.json:
In this file we can configure any rule we want. In the example we are telling prettier that when a semicolon is written,automatically delete it.
```
{
    "semi": false
}
```

To make sure that before commit an archive, the linter and the prettier had been passed, there are several ways. Here we use:
`npx mrm lint-staged`

To test it for our first commit, an unused variable will be declared

![image](https://user-images.githubusercontent.com/78100436/177220875-752df979-6538-4e11-8d8c-5f4cac43435f.png)


If we try to do our commit now

![image](https://user-images.githubusercontent.com/78100436/177220912-238e085d-3062-4640-b42a-3542a075805d.png)

![image](https://user-images.githubusercontent.com/78100436/177220957-bc4ed2d4-cb88-420f-acaa-72dad8d3b83d.png)

Our linter show us the error. 

This type of implementation helps to the consistency of the code, specially with teams.




