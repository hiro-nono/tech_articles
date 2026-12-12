# Kubernetes入門の前に
## 何者！？

Kubernetesとは、公式に「Kubernetes (K8s)は、デプロイやスケーリングを自動化したり、コンテナ化されたアプリケーションを管理したりするための、オープンソースのシステムです。」とあります。つまり、Dockerなどでコンテナ化したアプリケーションを適切なサーバーに配置したり、アクセス数に応じて台数を増減したりといった管理を、自動でやってくれるOSSというわけです。

なので、Kubernetesのアイコンマークは、舵輪になっています。アプリケーションの舵取りをしまっせということなのでしょう。

## どこで設定するの！？

Kubernetesへの指示は、YAMLファイルに書きます。このファイルをマニフェストと呼びます。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
        - name: hello
          image: nginx
```

書いたら、`kubectl apply -f hello.yaml` コマンドでKubernetesに渡します。

ただ、ファイルの中身は、本記事では、気にしなくていいです。さらに、上記コマンドを実行する必要もありません。

注目すべきところは、**宣言的**であるということです。つまり、「コンテナを3つ起動して」などの、手順書ではありません。「nginxが3つ動いている状態にする」という**あるべき姿**をあらかじめ**宣言**しておくというものです。

そのため、Kubernetesは、1つが落ちれば、また3つに戻してくれます。宣言した状態を、保ち続けてくれるのです。

```yaml
apiVersion: okane/v1
kind: Ginkou
metadata:
  name: watashi-no-kouza
spec:
  zandaka: 10000000000
  tsuuka: JPY
```

これを `kubectl apply` すれば、老後の心配もなくなります。