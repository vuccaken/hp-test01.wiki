2019-09-27

# GitHub Pages

## 1つのアカウントで複数のWebサイトを作る

### とりあえずできた方法

- まず、 `<username>.github.io` という名前のリポジトリを作成すれば、 `https://<usename>.github.io` でアクセスできる。
- 次に、適当にリポジトリを作成し、 `https://<username>.github.io/<repository name>/` でアクセスしようとすると失敗する。
- そこで、2つ目に作ったリポジトリで、新しく `gh-pages` というblanchを作成し、これをデフォルトのbranchに設定する。
- そうすれば、`https://<username>.github.io/<repository name>/` で、そのサイトにアクセスできる。

### ほかの方法

- userのwebページであれば、organizationを新たに作り、そのorganizationでサイトを作ればいい。
- 基本的に、github pasesは、1つのuserまたはorganizationにつき１つだけ、らしい。

## 参考

- https://teratail.com/questions/22644