Notes for self regarding the SophieBodek.github.io wiki!

### General
This is a personal academic webpage based on the [Jekyll Academic theme](https://github.com/NCSU-Libraries/jekyll-academic). There are other useful academic website templates, including the [academic-website-template by sbryngelson](https://github.com/sbryngelson/academic-website-template) or [academicpages](https://github.com/academicpages/academicpages.github.io).

### Modifying the Sidebar
To add personal info to the sidebar, use the */_config.yml* file. This is set up to link to social media profiles (Twitter, LinkedIn, etc.), academic profiles (Google Scholar, ResearchGate, etc.), or display personal info (affiliation, email, short bio, etc.). Can also modify the webpage color scheme from here.

If the */_config.yml* file is missing a certain type of profile, it can be added via the */_includes/_author-bio.html* file. For example, I added a Bluesky profile to the sidebar by editing the author bio html file (basically just followed the same pattern as other social media links), then modified the */_config.yml* file by adding my Bluesky handle. See the **Icons** section below regarding the social media, academic profile, or other icons/logos.  

### Homepage
Edit the homepage using the */index.md* file. 

### Icons
The Jekyll Academic theme originally came with Font Awesome v4(or so). To get new/updated icons, I installed FA v6.7.1 using [these instructions](https://sylhare.github.io/2023/12/05/Font-awesome-jekyll.html) (see **Self-hosted Installation** section and below; [another resource](https://docs.fontawesome.com/web/setup/host-yourself/webfonts) from FA). After downloading the most recent version of FA to */_sass/vendor/scss/* (the old FA v4 is in a folder called *.../font-awesome/*), and also the font files to */assets/webfonts/* (old FA v4 fonts are in a folder called *.../fonts/*), I then updated the paths in the */assets/css/main.scss* file. Also, [here](https://fontawesome.com/v4/examples/) is a resource for FA icon styles. The icons are referenced in the */_includes/_author-bio.html* file for social media logos, etc. There is also a separate source and process for academic icons, since FA doesn't have academic profile icons.

### Helpful References
- https://techsailor.github.io/jekyll/github-pages/github/2014/08/11/4-ways-to-use-jekyll-with-github-pages/
