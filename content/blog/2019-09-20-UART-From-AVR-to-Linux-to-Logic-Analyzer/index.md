---
title: "UART - From AVR to Linux to Logic Analyzer"
date: 2019-09-20T18:33:07-07:00
toc: true
tags: ['Embedded']
---

## UART - From AVR to Linux to Logic Analyzer

## Introduction

In this article, let's see how a program running on an Atmega328PU microcontroller
can communicate to the external world using UART. In order to run through this
exercise we need the below equipment.

1. [Atmega328PU Microcontroller](https://www.aliexpress.com/item/32973635527.html)
2. Breadboard
3. [AVR/USBASP programmer](https://www.aliexpress.com/item/32651814443.html)
4. [USB to TTL Adapter](https://www.amazon.com/Serial-Adapter-Signal-Prolific-Windows/dp/B07R8BQYW1)
5. [Logic Analyzer](https://www.aliexpress.com/item/33062091072.html)
6. [Digital Oscilloscope](https://www.aliexpress.com/item/33024255264.html)

## Atmega328PU pinout

It is an 8-bit microcontroller(uC) with the following pinout. All its digital pins
are grouped into 4 banks(PA/PB/PC/PD).
 ![Atmega328PU microcontroller pinout diagram](Atmega328PUPinout.png)

## USBASP programmer pinout

All of the pins highlighted on the uC with pink should be connected to the below
appropriate usbasp pins

![USBASP programmer pinout diagram](usbasp_pinout.png)

## Complete setup with host

Below is the complete setup and USBASP, USB to TTL adapter, Logic Analyzer
routed through a USB hub connected to the host machine. Hook the USB to TTL
Adapter to the TX pin to monitor the string in cutecom. Also, to actually see the
electrical signals transmitted on the TX pin, connect the Logic Analyzer channel
zero pin to the TX pin of the uC.

![Complete breadboard setup with USBASP, USB to TTL adapter, and Logic Analyzer connected via USB hub](setup.png)

## Simple UART program to send information out of Atmega328PU

The below sample program will initialize the UART and transmit "Hello UART" string
on the TXD(PD1) pin on the uC.

![Atmega328P UART register configuration reference](UART_Registers.png)

```c
#include <string.h>
#include <avr/io.h>
#include <util/delay.h>
#include <util/setbaud.h>

void USART_Init() {
    // Set baud rate
    // By default, atmega328p runs at 1Mhz without external oscilator
    // So as per the data sheet the UBBR value should be 6 for 9600 baud rate
    UBRR0H = 0;
    UBRR0L = 6;

    UCSR0A &= ~(1 << U2X0);

    // Enable receiver and transmitter
    UCSR0B = (1<<RXEN0)|(1<<TXEN0);
    // Set frame format: 8data, 1stop bit
    UCSR0C = (3<<UCSZ00);
}

void USART_Transmit(unsigned char data) {
    // Wait for empty transmit buffer
    while (!(UCSR0A & (1<<UDRE0)));
    // Put data into buffer, sends the data
    UDR0 = data;
}

int main() {
    char outstr[50] = "Hello UART \r\n";
  
    USART_Init();
    DDRB = 0xff;
    while (1) {
        for (int i = 0; i < strlen(outstr); i++) {
            USART_Transmit(outstr[i]);  // to test
        }
    }
  
    return 0;
}

```

Flash the above program to the uC(check references for the sample makefile) and
connect the USB to TTL adapter to the TX pin of the uC. Then fire up cutecom(as sudo)
and connect the appropriate ttyUSB and make sure the baudrate is set to 9600.

 ![USB to TTL adapter connected to microcontroller TX pin](USB_to_TTL_Adapater.png)
 ![UART output displaying Hello UART in cutecom terminal](UART_in_cutecom.png)

This confirms both the transmission of data from the uC and reception on the host
machine. But in order to actually look at the electrical signals we can use a
cheap logic analyzer. This logic analyzer works with [Saleae Logic Analyzer
software](https://www.saleae.com/downloads/).

Below are the waveforms captured and appropriately decoded in the logic analyzer
 software
 ![UART waveforms captured and decoded in Saleae Logic Analyzer software](UART_in_saleae_logic.png)

Finally, if you are curious, you can also watch the same on a cheap oscilloscope
 like below! ![UART signal viewed on oscilloscope](Final.png)

## References

- [Saleae Logic Analyzer](https://www.saleae.com/downloads/)
- [ATMega328P Datasheet](https://www.sparkfun.com/datasheets/Components/SMD/ATMega328.pdf)
