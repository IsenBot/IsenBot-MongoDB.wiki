## About installation

### You want to participate in the development of the project

***


First you need to downloads the zip file of the project or clone this repository

```
git clone https://github.com/IsenBot/IsenBot-MongoDB.git
```

Without permissions under this repo you'll have to fork the project

The bot run with node >= 16.9.0. Verify your version with

```
node -v
```

Then you have to install the dependencies :
```
npm install
```

### You want to host the project

***

The bot run with node >= 16.9.0

npm dev and run dependencies are separed in `package.json`.

Install run dependancies only :
```
npm install --only=prod
```
