# Welcome to the Ted-L.github.io wiki!

# This is a blog built using the **HUGO**.

## Commands and Instructions

### How to install HUGO

#### Install brew if not already
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
##### Add Homebrew to *PATH*

```
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/tedliu/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```
#### install hugo

```
brew install hugo
```

### HUGO command example

```
hugo new site tedblog //set up new site  
git clone https://github.com/vaga/hugo-theme-m10c.git themes/m10c //download theme  
hugo server -t m10c --buildDrafts //build the site locally to try with m10c template
hugo new posts/blog.md //create a blog
vi content/blog.md //create content

create on GitHub a new repository, name must be [name].github.io

hugo --theme=m10c --baseUrl="https://Ted-L.github.io/" --buildDrafts
cd public;git init;git add .;git commit -m "my first blog submission"
git remote add origin https://github.com/Ted-L/Ted-L.github.io.git //link remote url
git push -u origin master //if first push failed
the website will be https://ted-l.github.io/
```
#### Current template hugo-theme-zzo

```
cd /Users/tedl/Documents/Project/hugo/tedblog
hugo new content/en/posts/sgCare_week01.md
hugo server -t hugo-theme-zzo
hugo --theme=hugo-theme-zzo --baseUrl="https://Ted-L.github.io/" // disable draft
hugo --theme=hugo-theme-zzo --baseUrl="https://Ted-L.github.io/" --buildDrafts
git commit -m "my first blog submission"
git push
```