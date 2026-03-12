# syntax=docker/dockerfile:1
FROM opensuse/tumbleweed
RUN zypper ar -f obs://home:jirislaby:nonSCM/ my_home
RUN zypper --non-interactive --gpg-auto-import-keys refresh
RUN zypper --no-refresh --non-interactive install \
  awk \
  bash-completion \
  bc \
  bison \
  ccache \
  clang \
  diff \
  findutils \
  flex \
  gcc \
  git-core \
  libelf-devel \
  lld \
  llvm \
  make \
  neovim \
  ncurses-devel \
  openssl-devel \
  slaby-scripts \
  vim \
  vim-data

#RUN zypper --no-refresh --non-interactive install \

RUN cat <<EOF > /etc/vimrc
so /usr/share/vim/current/suse.vimrc
so /usr/share/slaby-scripts/vimrc
EOF
RUN echo ". /usr/share/slaby-scripts/bashrc" >> /etc/bash.bashrc.local
RUN ln -s "/usr/share/slaby-scripts/bash_profile" /etc/profile.d/slaby.sh

RUN useradd -u 16642 jslaby
USER jslaby
WORKDIR /src

ENTRYPOINT [ "/bin/bash" ]
