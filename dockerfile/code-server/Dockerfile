FROM ubuntu:20.04
ARG DEBIAN_FRONTEND=noninteractive
ENV TZ=Asia/Shanghai
ENV LC_ALL=en_US.UTF-8
ENV LANG=C.UTF-8
ENV LANGUAGE=C.UTF-8

RUN set -ux; \
  sed -i 's/http:\/\/archive.ubuntu.com\/ubuntu\//http:\/\/mirrors.aliyun.com\/ubuntu\//g' /etc/apt/sources.list \
  && apt-get update \
  && apt-get install -y \
  --no-install-recommends \
  unzip \
  lsof \
  nload \
  openssl \
  net-tools \
  dnsutils \
  git \
  zsh \
  openssh-server \
  locales \
  sudo \
  dumb-init \
  vim \
  curl \
  wget \
  bash-completion \
  python3 \
  python3-pip \
  python3-setuptools \
  build-essential \
  python3-dev \
  libssl-dev \
  libffi-dev \
  libxml2 \
  libxml2-dev \
  libxslt1-dev \
  zlib1g-dev && \
  apt clean && \
  rm -rf /var/lib/apt/lists/*



COPY scripts ./scripts

RUN sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" && \
    git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions && \
    git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting && \
    chmod +x ./scripts/*.sh && \
    ./scripts/add-zsh-plugins.sh zsh-autosuggestions zsh-syntax-highlighting && \
    chsh -s $(which zsh)

# 在最开始 source /etc/profile
RUN sed -i '1isetopt NULL_GLOB 2>/dev/null\nsource /etc/profile\nunsetopt NULL_GLOB 2>/dev/null' $HOME/.zshrc

# RUN chsh -s /bin/bash
# ENV SHELL=/bin/bash

RUN chsh -s $(which zsh)
ENV SHELL=/bin/zsh


# fixuid
ADD fixuid-0.5.1-linux-amd64.tar.gz /usr/local/bin/
RUN set -ux; \
  chown root:root /usr/local/bin/fixuid && \
  chmod 4755 /usr/local/bin/fixuid && \
  mkdir -p /etc/fixuid && \
  printf "user: coder\ngroup: coder\n" > /etc/fixuid/config.yml


# code_server
COPY code-server_4.13.0_amd64.deb /tmp/
RUN set -ux; \
  cd /tmp/ && \
  sudo dpkg -i code-server_4.13.0_amd64.deb && \
  rm -rf code-server_4.13.0_amd64.deb



# add user
RUN set -ux; \
  adduser --disabled-password --gecos '' coder && \
  adduser coder sudo && \
  echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers && \
  echo "coder ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers && \
  echo "root:P@ssw0rd" | chpasswd && \
  echo "coder:P@ssw0rd" | chpasswd && \
  locale-gen en_US.UTF-8


# add workspace
RUN chmod g+rw /home && \
  mkdir -p /home/coder/workspace && \
  mkdir -p /home/coder/.local && \
  chown -R coder:coder /home/coder && \
  chown -R coder:coder /home/coder/.local && \
  chown -R coder:coder /home/coder/workspace;


ENV PASSWORD=${PASSWORD:-P@ssw0rd}


USER coder


# fzf
COPY --chown=1000:1000 fzf /home/coder/.fzf
RUN set -ux;\
  /home/coder/.fzf/install


COPY ./extensions /home/coder/.local/extensions

RUN set -ux; \
  code-server --install-extension /home/coder/.local/extensions/bmalehorn.shell-syntax-1.0.5.vsix && \
  code-server --install-extension /home/coder/.local/extensions/codezombiech.gitignore-0.9.0.vsix && \
  code-server --install-extension /home/coder/.local/extensions/dbaeumer.vscode-eslint-2.4.0.vsix && \
  code-server --install-extension /home/coder/.local/extensions/foxundermoon.shell-format-7.2.5.vsix && \
  code-server --install-extension /home/coder/.local/extensions/jannek-aalto.shell-function-outline-1.2.2.vsix && \
  code-server --install-extension /home/coder/.local/extensions/mhutchie.git-graph-1.30.0.vsix && \
  code-server --install-extension /home/coder/.local/extensions/guttih.sheller-1.3.9.vsix && \
  code-server --install-extension /home/coder/.local/extensions/WaseemAkram.bashnsippets-1.0.7.vsix && \
  code-server --install-extension /home/coder/.local/extensions/Remisa.shellman-5.7.0.vsix && \
  code-server --install-extension /home/coder/.local/extensions/srobert0560.sr-ansible-snippets-0.2.31.vsix && \
  code-server --install-extension ms-ceintl.vscode-language-pack-zh-hans && \
  code-server --install-extension ms-python.python && \
  code-server --install-extension /home/coder/.local/extensions/piotrpalarz.vscode-gitignore-generator-1.0.3.vsix && \
  code-server --install-extension /home/coder/.local/extensions/PKief.material-icon-theme-4.25.0.vsix && \
  code-server --install-extension /home/coder/.local/extensions/tetradresearch.vscode-h2o-0.2.9.vsix && \
  code-server --install-extension /home/coder/.local/extensions/tkrkt.linenote-1.2.1.vsix


RUN set -eux; \
  sudo python3 -m pip install -U pip setuptools && \
  sudo python3 -m pip install requests autopep8 git-review -i https://mirrors.aliyun.com/pypi/simple



COPY entrypoint.sh /home/coder/.local/entrypoint.sh
COPY settings.json /home/coder/.local/share/code-server/User/settings.json


RUN set -eux; \
  sudo chmod +x /home/coder/.local/entrypoint.sh && \
  sudo chown coder /home/coder/.local/share/code-server/User/settings.json



WORKDIR /home/coder/workspace

EXPOSE 8080

ENTRYPOINT ["/bin/sh", "/home/coder/.local/entrypoint.sh"]
