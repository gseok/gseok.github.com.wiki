### Local 및 Real에서 빌드 배포시 path문제 수정
- jekyll 빌드중 아래와 같이 ```GitHub Metadata: No GitHub API authentication could be found.```가 발생하는경우
- index.html에 path들이 강제로 ```https://{username}.github.com/pages/{:username}```형태가 된다.
- local 혹은 real에서 해당 path가 되면 실제 path가 맞지 않아서 static serve가 실패하게 된다.
```
Configuration file: /home/travis/build/gseok/gseok.github.com/packages/v3.0/_config.yml
           Cleaner: Nothing to do for /home/travis/build/gseok/gseok.github.com/packages/v3.0/_site.
           Cleaner: Nothing to do for /home/travis/build/gseok/gseok.github.com/packages/v3.0/.jekyll-metadata.
           Cleaner: Nothing to do for .sass-cache.
Configuration file: /home/travis/build/gseok/gseok.github.com/packages/v3.0/_config.yml
            Source: /home/travis/build/gseok/gseok.github.com/packages/v3.0
       Destination: /home/travis/build/gseok/gseok.github.com/packages/v3.0/_site
 Incremental build: disabled. Enable with --incremental
      Generating... 
       Jekyll Feed: Generating feed for posts
   GitHub Metadata: No GitHub API authentication could be found. Some fields may be missing or have incorrect data.
                    done in 2.401 seconds.
 Auto-regeneration: disabled. Use --watch to enable.
```

- 해결
  - 1. https://github.com/settings/tokens  에서 Token을 추가한다.
  - 2. JEKYLL_GITHUB_TOKEN={:token} 형태가 export되어야 한다.
    - local의 경우 .zshrc 혹은 .bashrc 에서 ```export JEKYLL_GITHUB_TOKEN={:token}```를 추가한다.
  - 3. Travis-CI의 경우 'GITHUB_TOKEN'와 'JEKYLL_GITHUB_TOKEN'을 setting의 Environment Variables 에 추가한다.
  - 4. 다시 jekyll 빌드를 수행하여 ```JEKYLL_ENV=production bundle exec jekyll build```, ```GitHub Metadata```의 에러가 나는지 확인한다.
    - 정상적으로 설정하였다면 github metadata에러가 나지 않고, 빌드 결과의 index.html역시 정상적으로 설정되게 된다.
