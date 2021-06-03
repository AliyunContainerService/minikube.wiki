![minikube.jpg](https://ucc.alicdn.com/pic/developer-ecology/3923c02976574632b9293a7df64ae055.jpg)


为了方便大家开发和体验Kubernetes，社区提供了可以在本地部署的[Minikube](https://github.com/kubernetes/minikube)。由于网络访问原因，很多朋友无法直接使用minikube进行实验。在最新的Minikube中，已经提供了配置化的方式，可以帮助大家利用阿里云的镜像地址来获取所需Docker镜像和配置。

注：

*  本文已更新到 Minikube v1.20.0/Kubernetes v1.20+
*  如需更新minikube，需要更新 minikube 安装包
      * ```minikube delete``` 删除现有虚机，删除 ```~/.minikube``` 目录缓存的文件
      * 重新创建 minikube 环境
*  Docker Desktop 也为Mac/Windows用户提供了Kubernetes开发环境的支持 https://yq.aliyun.com/articles/672675 ，大家也可以试用

### 配置

#### 先决条件

安装 [kubectl](https://kubernetes.io/docs/tasks/kubectl/install/)

Minikube在不同操作系统上支持不同的驱动

* macOS
  * [Docker](https://minikube.sigs.k8s.io/docs/drivers/docker/) 缺省驱动
  * [xhyve driver](https://github.com/kubernetes/minikube/blob/master/docs/drivers.md#xhyve-driver), [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 或 [VMware Fusion](https://www.vmware.com/products/fusion)
* Linux
  * [Docker](https://minikube.sigs.k8s.io/docs/drivers/docker/) 缺省驱动
  * [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 或 [KVM2](https://minikube.sigs.k8s.io/docs/drivers/kvm2/)\
* Windows
  * [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 或 [Hyper-V](https://github.com/kubernetes/minikube/blob/master/docs/drivers.md#hyperV-driver) - 请参考下文

注：
* 由于minikube复用了docker-machine，在其软件包中已经支持了相应的VirtualBox, VMware Fusion驱动
* VT-x/AMD-v 虚拟化必须在 BIOS 中开启
* 在Windows环境下，如果开启了Hyper-V，不支持VirtualBox方式


#### 安装Minikube

您可以参考 https://minikube.sigs.k8s.io/docs/start/ 安装配置，下面提供了阿里云团队构建的版本

注：有问题和需求请到 Github 提 issue，https://github.com/AliyunContainerService/minikube/issues

**Mac OSX**

```
curl -Lo minikube https://kubernetes.oss-cn-hangzhou.aliyuncs.com/minikube/releases/v1.20.0/minikube-darwin-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/
```

**Linux**

```
curl -Lo minikube https://kubernetes.oss-cn-hangzhou.aliyuncs.com/minikube/releases/v1.20.0/minikube-linux-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/
```

**Windows**

下载 [minikube-windows-amd64.exe](https://kubernetes.oss-cn-hangzhou.aliyuncs.com/minikube/releases/v1.20.0/minikube-windows-amd64.exe) 文件，并重命名为 `minikube.exe`

### 启动

```
minikube start
```

为了访问海外的资源，阿里云提供了一系列基础设施，请按照如下参数进行配置。其中常见参数
* ```--driver=***``` 从1.5.0版本开始，Minikube缺省使用本地最好的驱动来创建Kubernetes本地环境，测试过的版本 ```docker```, ```kvm```
* ```--image-mirror-country cn``` 将缺省利用 registry.cn-hangzhou.aliyuncs.com/google_containers 作为安装Kubernetes的容器镜像仓库 （阿里云版本可选）
* ```--iso-url=***``` 利用阿里云的镜像地址下载相应的 .iso 文件 （阿里云版本可选）
* ```--registry-mirror=***```为了拉取Docker Hub镜像，需要为 Docker daemon 配置镜像加速，参考[阿里云镜像服务](https://cr.console.aliyun.com/cn-hangzhou/instances/mirrors)
* ```--cpus=2```: 为minikube虚拟机分配CPU核数
* ```--memory=2048mb```: 为minikube虚拟机分配内存数
* ```--kubernetes-version=***```: minikube 虚拟机将使用的 kubernetes 版本

安装minikube，缺省驱动

```
minikube start --cpus=4 --memory=4096mb
```

安装minikube，Docker驱动

```
minikube start --driver=docker
```

安装minikube，KVM2驱动

```
minikube start --driver=kvm2
```

打开Kubernetes控制台

```
minikube dashboard
```

![image](https://yqfile.alicdn.com/45690620c348d7be4a804880e3b7046f19e74c29.png)


对于使用Hyper-V环境的用户，首先应该打开Hyper-V管理器创建一个外部虚拟交换机，

![create](https://yqfile.alicdn.com/d165308ee88baf4adbe46c09b6d2596dea7bdfef.png)

![hyper_v](https://yqfile.alicdn.com/208a65dae18028cab8e9782803c7784ad110e0a6.png)



之后，我们可以用如下命令来创建基于Hyper-V的Kubernetes测试环境

```
.\minikube.exe start --image-mirror-country cn \
    --iso-url=https://kubernetes.oss-cn-hangzhou.aliyuncs.com/minikube/iso/minikube-v1.5.0.iso \
    --registry-mirror=https://xxxxxx.mirror.aliyuncs.com \
    --vm-driver="hyperv" \
    --hyperv-virtual-switch="MinikubeSwitch" \
    --memory=4096 
```

注：需要管理员权限来创建Hyper-V虚拟机

## 使用Minikube

Minikube利用本地虚拟机环境部署Kubernetes，其基本架构如下图所示。
![image](https://yqfile.alicdn.com/c03a43e0731ca579d1844fb44269fd2fd257bfb3.jpeg)

用户使用Minikube CLI管理虚拟机上的Kubernetes环境，比如：启动，停止，删除，获取状态等。一旦Minikube虚拟机启动，用户就可以使用熟悉的Kubectl CLI在Kubernetes集群上执行操作。


好了，开始探索Kubernetes的世界吧！:-)