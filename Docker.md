## 手順
1. `git clone --recursive` (あるいは`git update submodule --init --recursive`)
2. `./prepare-docker.sh` (あるいは`./prepare-docker.bat`)
3. `docker-compose up`

## トラブルシューティング
### no basic auth credentials
[a](https://foo.com)
[GitHub Packagesに公開したDockerイメージをpullする - Qiita](https://qiita.com/Freesia_t/items/f3488b5b735185a00f3c)()を参考に、GitHub上で`read:packages`をスコープに持つPersonal Access Tokenを作る。その後、
```shell
docker login -u <GitHubのユーザー名> --password-stdin docker.pkg.github.com
```
を実行、Personal Access Tokenをペーストして認証を行う。