
### ESLint

Before sending PR from your branch, set the `eslint` setting as following.
![ESLint Settings](https://user-images.githubusercontent.com/46814676/97725650-c6490400-1b11-11eb-8a63-38d00384debc.JPG)

In order to reset the settings, follow the commands below.

(We assume that eslint is already installed. If not installed, `npm install eslint --save-dev` in `frontend` directory)

`$ cd frontend`//go to frontend directory

`$ ./node_modules/.bin/eslint --init`

After setting options as specified above, it should be able to successfully run `yarn start` in `frontend` directory without any error.

***
