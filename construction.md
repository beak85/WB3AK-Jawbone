# Parts List

A total balloon build in this configuration can be launched for about $60. There are more inexpensive ways to do this! Using  Polycrystalline
Solar Panels can save at least $20, but the are very fragile and difficult to solder without breaking. This is a configuration I use with
my students because it is easier to build successfully. We have had the payload be bouncing across the ground at launch and they still worked fine.
This configuration also works well at the low solar angles that occur during the school year.

You may have some of the wire and other supplies on hand. Most of the items in that section will last for many, many flights and are useful
for other projects too. The capacitor sizes aren't super-critical. You could go slightly larger or smaller capacitance ratings and be OK, but keep the 
voltage ratings.

#### Hardware
1 x Jawbone Balloon Tracker $25.00 (How to order page coming soon)  
1 x [Cymylar Party Baloon](https://www.amazon.com/Balloons-Transparent-Meteorogical-Birthday-Babyshower/dp/B0F28ZWPY6) $5.00  
2 x [PowerFilm MPT3.6-150 3.6V 100 mA Solar Module](https://www.californiapc.com/Portable-Solar-Chargers/PowerFilm-Classic-Application-Series/MPT3-6-150.html) @ $12.28 - Total: $24.50  
1 x [Tantalum Capacitor 22uF](https://www.amazon.com/dp/B0GC7GRN5R) - $1  
2 x [3V 3.3F Super Capacitor Winding Type](https://www.amazon.com/dp/B0D9D3KLXV) - $1.25 - $Total: 2.50  
2 x [TL431 TO-92 Positive Adjustable Voltage Regulator IC](https://www.amazon.com/dp/B083TQL5K8) - $0.08 (Pack of 100 @ $8.00)  

#### Supplies
2 x 17 ft [32 AWG Magnet Wire](https://www.amazon.com/dp/B08N1FCMV9)  (1 lb roll @$33)  
1 x Short pieces (48 mm) - [20 AWG Magnet Wire](https://www.amazon.com/dp/B08N1FCMV9)  (1 lb roll @ $33)   
4 x 6 in pieces of [26 AWG Magnet Wire](https://www.amazon.com/dp/B08N1FCMV9)  (1 lb roll @ $33)  
20 ft [Braided Fishing Line](https://www.amazon.com/dp/B08RYN2XXN) (150 yards roll @ $14)  
2 ft [Kapton Tape](https://www.amazon.com/dp/B07RZYY2T1) ($13 for a 4 pack)


# Configuration of the Tracker

### Installing Firmware
- Download he pre-compiled firmware (JAWBONE.uf2) from the [build](https://github.com/beak85/WB3AK-Jawbone/tree/main/build) folder in this repository.
- The first time the tracker is connected to a computer over USB, the RP2040 shows up as a USB thumb drive. Drag and drop JAWBONE.uf2 onto it.
- The tracker will reboot and show up as a USB device.
  - Open Device Manager in Windows to see which COM port the tracker is using. You will need it in the next step.
<img width="507" height="232" alt="devmanager" src="https://github.com/user-attachments/assets/0ffb2dbe-310d-4223-81df-91322b50c878" />

### Configure PuTTY
- Unplug the tracker.
- Set up PuTTY
  - Connection type should be 'Serial'
  - Use the COM port you noted above in the Serial Line box.
  - Set the speed to 115200 baud.
<img width="448" height="438" alt="image" src="https://github.com/user-attachments/assets/9f387008-f234-40dd-8dc2-643076b7ddf8" />


- Be ready to do these next steps quickly!
  - Plug in the tracker
  - Click 'Open' in PuTTY immediately
  - Start tapping the space bar to interrupt the boot process. 
  - This should bring up the configuration menu:

- Go through each of the settings, even if they appear to be set already
  - Callsign: ?????? (Set to your valid callsign for the band you are using)
  - U4B Channel: ### (Reserve your channel first at https://traquito.github.io/channelmap/)
  - Band: H (20M)
  - Verbocity: 0 
  - Optional debug: 0
  - Telemetry config: Use 72- (for Detailed tracking and one sensor)
<img width="671" height="355" alt="image" src="https://github.com/user-attachments/assets/26830313-3237-4183-94c1-f86505c14bdd" />


# Assembling and Soldering the Tracker

### Intall the Capacitor

PowerFilm (amorphous silicon) panels are high voltage, but low current. When the GPS switches on, or the booster draws a burst, 
the board briefly wants more current than the panels can deliver. With only the panels feeding it, the input voltage will collapse 
and the board will reset. A 22 µF capacitor supplies the burst for those microseconds to milliseconds, then the panels refill it.
Use a tantalum capacitor - they do well with the extremely cold temperatures they will face.

Solder in the 22 µF tantalum capacitor of at least 10V rating across the 5v and ground terminals. If you aren't using a supercap (below)
with voltage regulators, then you want to use a 1W 5.6V Zener Diode across those terminals as well to prevent an overvoltage which
can wreck the board.

<img width="300" height="360" alt="cap" src="https://github.com/user-attachments/assets/416ef16c-bf69-468a-bfbf-d0225aef1d9c" />
<img width="300" height="400" alt="cap_back" src="https://github.com/user-attachments/assets/ff59e183-3cc9-4ff5-8de4-fc540f19ee13" />


### Installing the GPS Antenna

A stub antenna works well. Cut a short piece of magnet wire to 46mm. You can start slightly long, around 48 mm. If satellite count or fix time 
is poor, trim about 1 mm at a time. I find that 46mm works well. The board itself functions as the ground plane, so nothing is needed on the ground pad.  
<img width="282" height="376" alt="IMG_7243" src="https://github.com/user-attachments/assets/791c2518-6f6f-40c5-b440-9de6a5ce1096" />


### Building the Supercaps and Balancer

This is using two 3V 3.3F super capacitors with two TL431A regulators to balance them and limit them. Basically, you want to wire a reglator
across each cap, tying the reference and cathode to the positive lead of the cap which is the longer lead and has no stripe. Those are the outermost 
pins of the regulator. The anode of the regulator gets soldered to the negative lead of the cap, which is shorter and has the stripe. This limits each
capacitor to 2.5V. The two caps are then soldered together in series, positive to negative, for a total of 5V. This leaves the outer two leads, one positive, 
one negative to connect to the panels and the input of the tracker.

<img width="240" height="155" alt="schematic" src="https://github.com/user-attachments/assets/a1cd6795-1abc-4973-8779-990ae8ef0740" />
<img width="300" height="268" alt="IMG_7183" src="https://github.com/user-attachments/assets/dc4fe654-ebc2-491a-9fe6-71745c53235b" />
<img width="300" height="296" alt="IMG_7187" src="https://github.com/user-attachments/assets/60abe642-2733-4657-bfcb-853b5c93a218" />


### Installing a One-wire Sensor (Temperature Sensor) - _OPTIONAL_

A One-Wire Sensor is a bit of a misnomer because they have three wires. One for supply voltage, one for ground, and ONE WIRE for data.
The Jawbone board has a series of three pads that work perfectly for this. This example is using a DS18B20 digital temp sensor. I'm still
experimenting with these and not sure how accurate they are, but they should be more accurate than anything built into the board. One of the
issues I suspect is that the board actually warms the temperature sensor. Leaving the leads long to keep it away from the board, and making
it is shaded, should give better results than being close to the board and in direct sunlight. The ground is on the left when looking at
the flat side, the source is on the right and data is the center pin. For these to work, they also need a 4.7K resistor soldered between the 
source and data pins.

<img width="378" height="584" alt="temp sensor" src="https://github.com/user-attachments/assets/73ac6dda-7aa1-4d9a-8648-e08526b02e94" />


# Assembling The Payload

I use a small rectangle of foam plate, just larger than the tracker or supercap package. use a strong piece of tape (Tyvek or Kapton), the same width as
the foam. Adhere tape to one face of the foam and wrap it over the carbon fiber bar and onto the back of the foam. This will be the 'meat'
of the payload 'sandwich'. The tracker is placed on one side with the long leads of the capacitor poked through the foam. The supercap package
is attacked to the back side and the leads are soldered, positive to positive, negative to negative.

<img width="300" height="383" alt="IMG_7272" src="https://github.com/user-attachments/assets/ec7d5745-eecf-4fb1-9e8d-37f45f886519" />
<img width="300" height="370" alt="IMG_7274" src="https://github.com/user-attachments/assets/ab9ed1de-a6ff-47f5-94de-71118b412f50" />


### Cutting the Antennas and support lines
  - Get some carboard tubes to wind your antennas on. Weigh them NOW, while they are empty.
  - Cut two wires at 17ft each for the 20M band.
  - Cut a support line from braided, strong fishing line. Make it at least 18ft, excess can be trimmed later.
  - The platform should be supported by the fishing line, NOT the antenna wire.
  - Use small bits of tape to attach the antenna to the support line.
    - The antenna should have some slight slack when the line is taut.
    - Leave some excess wire at the end that will be solder into the board.
  - For the trailing leg of the dipole, make sure to attach it to the platform for strain relief. Don't let it hang by the solder joint.
  - Wind each leg onto a tube (weight the tubes FIRST). The ends get wound on first, leaving some the free end to solder to the board.
    - I cut a small slit in each end of the tube and wedge the wire/string into the slit to hold it.

<img width="300" height="446" alt="picoballoon_line_diagram" src="https://github.com/user-attachments/assets/eca5536c-9cc3-4671-96a3-e4a9f477ff28" />
<img width="225" height="446" alt="picoballoon_photo_labeled" src="https://github.com/user-attachments/assets/bf60f7d3-02bc-4d53-b8dc-e02a8e970d07" />


### Soldering Solar Cells and Final Assembly of the Payload

Solar cell configurations vary widely. The simplest is a flat panel that hangs horizontally. The problem with those is that they require higher
solar angles (angle of the sun to the earth) before they turn on. Other configurations use paneles that angle towards the horizon or even hang
vertically work too. In the winter months, when the sun doesn't get high in the sky, the horizontal panels struggle and may only communicate during mid-day
or not at all if they are too far towards the pole. Vertical and angled panels require supercaps to support them for the times when they may not be 
facing directly enough to the sun if (when) they spin. They also require more panels, which add weight.

- Powerfilm is more expensive than crystaline panels. 
- PowerFilm is durable while crystalline cells snap if you look at them the wrong way.
- Crystalline cells are more efficient and lighter weight than PowerFilm. 

I have been flying PowerFilm configurations with my students because they are rugged and don't require great soldering skills. Some of my students
have risen to the challenge and are trying crystalline cells.

This configuration was based on designs developed by BrianB (N6CVO). I has been extremely reliable for us, even at low solar angles. It uses 	
PowerFilm MPT3.6-150 panels, folded over a 1mm carbon fiber rod. The panels are wired in parallel. There are no blocking diodes. This is using 
some small drink stirrers (straws) taped on the bottom edges. I believe you could use these same stirrers as the top of the tent in place of the 
carbon fiber rod too.

<img width="482" height="300" alt="assembled" src="https://github.com/user-attachments/assets/98993cf2-2b13-4454-8b15-32a2c0b31dfa" />

- Use small wire to solder the positive buses of the panels together then to the positive side of the board/supercap connection.
- Use the same wire to solder the negative buses of the panels together then to the negative side of the board/supercap connection.

- Tie the support line to the payload
- Solder the each antenna wire to an RF output pad on the tracker.
  - Make sure to fasten the wires to the payload (a small piece of tape) and that there is a bit of slack so they don't stress the solder connection.

# Preparing the Balloon

### Weighing and Calculating Payload and Desired Lift

  - Weigh everything in the assembled payload.
  - Subtract the weight of the tubes.
  - add ~7 grams of free lift - this is the target net lift for your balloon.

### Fill the Balloon to the Target Lift



