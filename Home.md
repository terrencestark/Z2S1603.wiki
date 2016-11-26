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
    private:
    uint8_t data1[4];								// [2][3][4][5]
    uint8_t data2[4];								// [6][7][8][9]
    uint8_t data3[4];								// [10][11][12][13]
    uint8_t end;
```

# Arduino Lib reference
## Functions
### init
```CPP
    // construct with no parameters
    DataFrame df_send;
    DataFrame df_rcev;
```

### resolve origin byte stream
```CPP
    // definition
    void setDataByOriginByteStream(uint8_t * ori_byte_stream, int len); //buffer with byte stram, lenth of data
    // use
    df_rcev.setDataByOriginByteStream(rcv_data_buf, ori_frame_len);
```

### Get data
Get type information of message directly.
```CPP
    int mes_type = new_rcev_df.msg_type;
    int sub_type = new_rcev_df.sub_type;
```

### Get data value of message.
```CPP
    // definition
    uint32_t getValueInt(uint8_t index);  //get int value of 4 bytes fomatted data, index= 1, 2, 3
    // use
    int iValue_3 = new_rcev_df.getValueInt(3);

    // definition
    double getValueDouble(uint8_t index);  // after we use internal algorithm save float into int byte
    // use
    int dValue_3 = new_rcev_df.getValueDouble(3);
```

### Build message to send
```CPP
    // format dava value
    // definition
    // int value is uint32_t already
    uint32_t double2int32(double data);
    // use
    uint32_t value = df_send.double2int32(26.5);

    // definition 
    //// the different is mes_type settting
    void setOperationDF(uint8_t _sub_type, uint32_t operation_1, 
		uint32_t operation_2, uint32_t operation_3);
    void setDataDF(uint8_t _sub_type, uint32_t data_1, 
		uint32_t data_2, uint32_t data_3);
    // use
    df_send.setDataDF(1, value, 30, 35);
```

### Send data
```
    // definition
    uint8_t makeSendData(uint8_t * databuf[32]);
    // use
    int ds_len = df_send.makeSendData(&send_data_buf); // needs an external 32 bytes space, malloc by user
    Serial.write(send_data_buf, ds_len);  // without /r/n
```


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

## make message and send to port
```CPP
    uint32_t value = df_send.double2int32(26.5);
    df_send.setDataDF(1, value, 30, 35);
    int ds_len = df_send.makeSendData(&send_data_buf);
    Serial.write(send_data_buf, ds_len); 
```