The L2 trigger type is represented by the bits 16-23 of ``TriggerTypeWord``: 
- L2 trigger type (not definite) for physics triggers is always 0x03
- L2 trigger type for special triggers is 0xff for SOB(Start Of Burst) and 0xff for EOB(End Of Burst)
- L2 trigger type for bypassed events is 0xff