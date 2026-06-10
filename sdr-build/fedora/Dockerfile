FROM fedora AS builder
RUN dnf -y update
RUN dnf -y install make cmake gcc g++ git udevadm
RUN dnf -y install lsusb
RUN dnf -y install libusb1-devel rtl_433

WORKDIR /root
RUN git clone https://github.com/rigexpert/libfobos.git
WORKDIR /root/libfobos
RUN mkdir build
WORKDIR /root/libfobos/build
RUN cmake ..
RUN make
RUN make install 
RUN udevadm control --reload-rules
RUN udevadm trigger

