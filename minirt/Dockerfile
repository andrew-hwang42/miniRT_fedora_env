FROM fedora:latest

ENV XDG_RUNTIME_DIR=/tmp/runtime-root

RUN dnf -y update && \
	dnf -y install \
		gcc \
		make \
		bash \
		valgrind \
		bc \
		libX11-devel \
		libXext-devel \
		libXrender-devel \
		libbsd-devel \
	&& dnf clean all

WORKDIR /usr/src/workspace

COPY . .

RUN mkdir -p $XDG_RUNTIME_DIR && chmod 700 $XDG_RUNTIME_DIR

RUN cc --version
RUN make
RUN chmod +x entrypoint.sh

ENTRYPOINT ["/usr/src/workspace/entrypoint.sh"]