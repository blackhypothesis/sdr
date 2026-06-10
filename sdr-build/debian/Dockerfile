FROM debian:latest AS builder
RUN apt-get update
RUN apt -y install make
RUN apt -y install cmake
RUN apt -y install g++
RUN apt -y install vim
RUN apt -y install git

# RUN apt -y install libusb-1.0-0-dev

RUN git clone https://github.com/rigexpert/libfobos.git

