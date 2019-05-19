# Prerequisites for Mac/Linux

### Install Brew
Mac : 
[Here](https://www.howtogeek.com/211541/homebrew-for-os-x-easily-installs-desktop-apps-and-terminal-utilities/)

Linux : 
[Here](https://docs.brew.sh/Homebrew-on-Linux)

Once you have brew installed
 
### Install postgresql
` brew install postgresql `
### Install RVM and Ruby 2.5.1
``` 
curl -L https://get.rvm.io | bash -s stable --auto-dotfiles --autolibs=enable --ruby
rvm get stable --autolibs=enable --auto-dotfiles
rvm install 2.5.1
rvm use 2.5.1 
```

### Install NPM 
` brew install node `

### Install bundler
` rvm @global do gem install bundler ` 

### Cloning and Install
```
git clone git@github.com:osu-cascades/batabase.git
cd .batabase/ 
npm run init
```

### AWS Account for image storage
Get a AWS account.

Create a s3 bucket.

Copy the `.env.example` file to `.env`
```
cp .env.example .env
```
Add your AWS key ID , access secret, region and bucket name to the .env file.



### Running it finally
`rails server`

`./bin/webpack-dev-server`

`bundle exec guard`

Development
- Guard
- Webpack assets
- Using the Procfile