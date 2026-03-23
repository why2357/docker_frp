FROM alpine:3.19

ARG FRP_VERSION=0.68.0

RUN apk add --no-cache wget tar && \
    wget https://github.com/fatedier/frp/releases/download/v${FRP_VERSION}/frp_${FRP_VERSION}_linux_amd64.tar.gz && \
    tar -xzf frp_${FRP_VERSION}_linux_amd64.tar.gz && \
    mv frp_${FRP_VERSION}_linux_amd64/frpc /usr/bin/ && \
    rm -rf frp_${FRP_VERSION}_linux_amd64*

COPY frpc.toml /etc/frp/frpc.toml

ENTRYPOINT ["frpc", "-c", "/etc/frp/frpc.toml"]