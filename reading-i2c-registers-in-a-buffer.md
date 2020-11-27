David Peterson  10:54 AM
When calling the blockingReadMultipleI2CRegisters function, what happens if I go beyond the registerCount? Will it continue reading other registers? Or have you allocated a block of memory and copied the specific registers into it?






Carl  11:06 AM
The AVR module has an internal, shared, global buffer of size 128 bytes that it uses for reading in I2C or SPI data. It is overwritten with each operation like this. This function is in the “master I2C” section, meaning its run when you are the I2C master. The function receives bytes from the addressed slave, sending ACK at the end of each one until it reaches registerCount bytes, then on the last one (or if you reached buffer end) it sends NACK to the slave to indicate it has finished reading.
11:06
So it cannot overrun the internal buffer, you can only receive a maximum of 128 bytes from a slave.
11:07
After that, you get back a pointer to these bytes.
11:07
Are you asking about whether swift will allow you to index past the end of the memory buffer with an unsafe pointer? It will… that’s why it’s called “unsafe”!
11:08
So it’s the responsibility of the calling code to check buffer indexing matches the register count, otherwise you’ll read nonsense data.
11:11
If you read more than 128 byte offset then you’ll access RAM outside of the global I2C buffer. The MCU will let you do this without crashing as there’s no memory protection, although running 128 bytes over your window would take some determination. In the more likely event that you do something like let buffer = blockingReadMultipleI2CRegisters(slaveAddress: xxx, registerStart: yy, registerCount: 4) and then index into the buffer like let r = buffer[6], then you’ll just get whatever garbage data was in the buffer before your read.
11:13
As to what the slave device will do if you overrun the amount on the data sheet? That’s down to the firmware on that particular chip I think. So if you want to receive quaternion data from your accelerometer and it’s 3 double bytes (6 bytes total) but you request 8 bytes, let buffer = blockingReadMultipleI2CRegisters(slaveAddress: xxx, registerStart: yy, registerCount: 8) … I’m not sure what your slave device would do. It might serve up 6 real bytes, two zeros, or 6 real bytes, 2 junk, or it might stop the transfer or even (in the worst case I can think of) hang the bus so your program hangs.
11:15
(I2C is notoriously sensitive to a broken or badly configured/written device being able to hang the bus and stop all devices on the bus from working, including the microcontroller, which often hangs waiting for an ACK or similar, because the I2C protocol does not have timeouts as it was written in the 1980s. As I understand it, that’s why the SMBus protocol was written as a sort of next generation I2C, to fix some of it’s flaws, including better control of the bus if one peripheral is faulty.)