> ## ESLint

conf goes here


`yarn add eslint-config-prettier -D`
* This rule is going to deactivate all prettier rules that are gonna cause conflict with the linter.

***
> ## Prettier
`yarn add prettier`

Añadimos carpeta .prettierignore con .next as a value, thatwill ignore the next folder, in order to not check it all the time we want to check errors with `npm prettier . --check`.
After the check we can fix the errors with `npm prettier . --write`.



