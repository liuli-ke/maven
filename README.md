# Maven Image

>  构建是因为官方没有这个版本arm的镜像

## 使用方式


```bash
$ docker pull liulik/maven:v3.6.3-jdk8
$ docker run --rm -v \$(pwd):/workspace -w /workspace liulik/maven:v3.6.3-jdk8 clean compile
$ docker run --rm -v \$(pwd):/workspace -w /workspace liulik/maven:v3.6.3-jdk8 clean package
```
