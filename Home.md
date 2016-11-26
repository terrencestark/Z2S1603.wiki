Welcome to the Z2S1603 wiki!

# About TSP
TSP is TS-protocol, a tiny but useful protocol for byte stream transmission. We can use it on serial port or socket data transmission. 
TSP defined a 17 bytes protocol format including a head, a tail, one byte for meg type, one byte indicating subtype, and 4 bytes * 3 data fields. To make sure the integrity of one message, TSP has escape mechanism for head and tail.
```CPP
    // TSP format
    uint8_t start[2];
    uint8_t msg_type; // example :1 for data, 2 for operation 			// [0]
    // payload
    uint8_t sub_type;								// [1]
    uint8_t data1[4];								// [2][3][4][5]
    uint8_t data2[4];								// [6][7][8][9]
    uint8_t data3[4];								// [10][11][12][13]
    uint8_t end;
```
# Arduino Lib reference
## init
## 

# Arduino Lib Example
## init
* Define two `DataFrame` for receive and send data after including TSP.h.
    ```CPP
        DataFrame df_send;
        DataFrame df_rcev;
    ```
* If we want to send data, we need a space for at least 32 bytes which we do malloc by ourself. 
    ```CPP
        uint8_t * send_data_buf;
        send_data_buf = (uint8_t *)malloc(sizeof(uint8_t)*32); // need malloc.h
    ``` 
* To receive data we need a buffer for data stream.
    ```CPP
        uint8_t rcv_data_buf[64];
    ```

## get data form serial port
See example 'basicFramework', in loop() funciotn. When we get a stream from `start` to `end`, we use object 'df_rcev' to get format data of this origin data stream.
```CPP
    df_rcev.setDataByOriginByteStream(rcv_data_buf, ori_frame_len); 
```
And we can handle df_rcev that has our transmission values.

## util
## setter
## getter