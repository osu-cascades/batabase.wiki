# Prerequisites for Mac/Linux

### Install Brew
Mac : 
[Here](https://www.howtogeek.com/211541/homebrew-for-os-x-easily-installs-desktop-apps-and-terminal-utilities/)

Linux : 
[Here](https://docs.brew.sh/Homebrew-on-Linux)

Once you have brew installed
 
### Install postgresql
``` brew install postgresql ```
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
``` git clone git@github.com:osu-cascades/batabase.git ```
``` cd .batabase/ ```
``` npm install ```
``` bundle install ```

### AWS Account for image storage

Development
- Guard
- Webpack assets
- Using the Procfile