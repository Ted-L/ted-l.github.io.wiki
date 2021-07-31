# Welcome to the Ted-L.github.io wiki!

# This is a blog built using the **HUGO**.

## Commands and Instructions

### HUGO command example

```
hugo new site tedblog //set up new site  
git clone https://github.com/vaga/hugo-theme-m10c.git themes/m10c //download theme  
hugo server -t m10c --buildDrafts //build the site locally to try with m10c template
hugo new post/blog.md //create a blog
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
hugo new content/en/posts/sgCare_week01.md
hugo server -t hugo-theme-zzo
hugo --theme=hugo-theme-zzo --baseUrl="https://Ted-L.github.io/" // disable draft
hugo --theme=hugo-theme-zzo --baseUrl="https://Ted-L.github.io/" --buildDrafts
```