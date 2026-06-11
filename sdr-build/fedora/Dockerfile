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

WORKDIR /root
RUN git clone https://github.com/pothosware/SoapySDR.git
WORKDIR /root/SoapySDR
RUN mkdir build
WORKDIR /root/SoapySDR/build
RUN cmake ..
RUN make
RUN make install

WORKDIR /root
RUN git clone https://github.com/rigexpert/libfobos-sdr-agile.git
WORKDIR /root/libfobos-sdr-agile
RUN sed -i 's/scan->wavs + channel/\*(scan->wavs + channel)/g' eval/fobos_sdr_scanner_main.c
RUN mkdir build
WORKDIR /root/libfobos-sdr-agile/build
RUN cmake ..
RUN make
RUN make install


WORKDIR /root
RUN git clone https://github.com/rigexpert/SoapyFobosSDR.git
WORKDIR /root/SoapyFobosSDR
RUN mkdir build
WORKDIR /root/SoapyFobosSDR/build
RUN cmake -DCMAKE_POLICY_VERSION_MINIMUM=3.5 ..
RUN make
RUN make install



WORKDIR /root
RUN git clone https://github.com/rxseger/rx_tools.git
WORKDIR /root/rx_tools
RUN cmake -DCMAKE_POLICY_VERSION_MINIMUM=3.5 .
RUN make

WORKDIR /root