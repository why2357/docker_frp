FROM alpine:3.19

ARG FRP_VERSION=0.68.0

# 安装依赖.apk是Alpine 的包管理器
RUN apk add --no-cache wget tar && \
    wget https://github.com/fatedier/frp/releases/download/v${FRP_VERSION}/frp_${FRP_VERSION}_linux_amd64.tar.gz && \
    tar -xzf frp_${FRP_VERSION}_linux_amd64.tar.gz && \
    mv frp_${FRP_VERSION}_linux_amd64/frps /usr/bin/ && \
    rm -rf frp_${FRP_VERSION}_linux_amd64*
# 清理文件减小镜像体积（非常重要的优化点）

COPY frps.toml /etc/frp/frps.toml

EXPOSE 7000 7500 8000-9000

ENTRYPOINT ["frps","-c","/etc/frp/frps.toml"]