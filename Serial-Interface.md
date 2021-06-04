The serial interface is what the GameCube uses to communicate with the controllers. There are a few important registers in the SI: the SISR (Serial Interface Status Register), the SICOMCSR (Serial Interface COMmunication Control Status Register) and the SI buffer. To communicate with the serial ports (which is where the joypads are), it buffers data to the SI buffer and sends a start command in SISR. It will handle the response in an interrupt (which were actually causing most of my problems). 

The SICOMCSR holds the following bits (from YAGCD):

<table>
<thead>
  <tr>
    <th>bit(s)</th>
    <th> </th>
    <th>description</th>
    <th></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>31</td>
    <td>r</td>
    <td>TCINT - Transfer Complete Interrupt Status</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>read</td>
    <td>0</td>
    <td>transfer complete interrupt not requested</td>
  </tr>
  <tr>
    <td></td>
    <td> </td>
    <td>1</td>
    <td>transfer complete interrupt has been requested</td>
  </tr>
  <tr>
    <td></td>
    <td>write</td>
    <td>0</td>
    <td>no effect</td>
  </tr>
  <tr>
    <td></td>
    <td> </td>
    <td>1</td>
    <td>clear transfer complete interrupt</td>
  </tr>
  <tr>
    <td>30</td>
    <td> </td>
    <td>TCINTMSK - Transfer Complete Interrupt Mask (*1)</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>0</td>
    <td>interrupt masked</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>1</td>
    <td>interrupt enabled</td>
  </tr>
  <tr>
    <td>29</td>
    <td> </td>
    <td>COMERR - Communication Error</td>
    <td></td>
  </tr>
  <tr>
    <td> </td>
    <td> </td>
    <td>0</td>
    <td>ok</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>1</td>
    <td>error (see SiSr for the cause)</td>
  </tr>
  <tr>
    <td>28</td>
    <td> </td>
    <td>RDSTINT - Read Status Interrupt Status (*2)</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>read</td>
    <td>0</td>
    <td>Read Status Interrupt Not Requested</td>
  </tr>
  <tr>
    <td></td>
    <td> </td>
    <td>1</td>
    <td>Read Status Interrupt Requested</td>
  </tr>
  <tr>
    <td></td>
    <td>write</td>
    <td>0</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td> </td>
    <td>1</td>
    <td>Clear Read Status Interrupt</td>
  </tr>
  <tr>
    <td>27</td>
    <td> </td>
    <td>RDSTINTMSK - Read Status interrupt Mask (*3)</td>
    <td></td>
  </tr>
  <tr>
    <td> </td>
    <td>0</td>
    <td>masked</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>enabled</td>
    <td></td>
  </tr>
  <tr>
    <td>25-26</td>
    <td>c</td>
    <td>Channel Number (?)</td>
    <td></td>
  </tr>
  <tr>
    <td>24</td>
    <td>s</td>
    <td>Channel Enable (?)</td>
    <td></td>
  </tr>
  <tr>
    <td>23</td>
    <td> </td>
    <td>unused/reserved</td>
    <td></td>
  </tr>
  <tr>
    <td>16-22</td>
    <td>m</td>
    <td>OUTLNGTH - Communication Channel Output Length (*4)</td>
    <td></td>
  </tr>
  <tr>
    <td>15</td>
    <td> </td>
    <td>unused/reserved</td>
    <td></td>
  </tr>
  <tr>
    <td>8-14</td>
    <td>n</td>
    <td>INLNGTH - Communication Channel Input Length (*4)</td>
    <td></td>
  </tr>
  <tr>
    <td>7</td>
    <td>e</td>
    <td>Command Enable (?)</td>
    <td></td>
  </tr>
  <tr>
    <td>6</td>
    <td>b</td>
    <td>callback enable</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>bit</td>
    <td>Description</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>0</td>
    <td>no callback</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>1</td>
    <td>callback enabled</td>
  </tr>
  <tr>
    <td>1-2</td>
    <td></td>
    <td>00</td>
    <td>Channel 1</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>01</td>
    <td>Channel 2</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>10</td>
    <td>Channel 3</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>11</td>
    <td>Channel 4</td>
  </tr>
  <tr>
    <td>0</td>
    <td> </td>
    <td>TSTART - Transfer Start (*6)</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>read</td>
    <td>0</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td> </td>
    <td>1</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>write</td>
    <td>0</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td> </td>
    <td>1</td>
  </tr>
</tbody>
</table>

I did not use all these bits for emulation. What the demo's I used did was: Set COMCSR to some value: It set the channel it wanted to communicate with, enabled TCINTMSK and set the length of the transfer. I actually ignored the transfer length settings, because the controller responds with certain data to certain commands anyway.

I don't know what command/callback enable mean. COMERR I kept at 0, because in my emulators, all transfers happen perfectly. RDSTINTMSK was set to 0, but it should enable an interrupt whenever data is received as far as I can tell. It also writes 1 to the TSTART, which I then immediately reset to 0 to mark the transfer as complete. The interrupts I delay for a few cycles, but I could have thrown those immediately as well.

SISR I only touch a few bits. For disabled joypads (1-3 in my case) I set the NOREPn bits to signify there is no response. I also clear the WRSTn bits on read so that the buffer always appears as read. Writes to SISR can cause the buffered data in SIBUF to be transferred to the SI channels. The controllers will reply with responses, or set data in the SI joypad registers when they receive data.

YAGCD flips the meaning of the RDSTn bits in SISR!
1 means there is data to be read, otherwise the CPU will skip over this and not read the pad data. 
