# Tidbis that should not be lost, but we're lazy to properly classify

## Encoder's #ON bits, (Subutai) 

[ w >= 3] ...A reasonable value though would be much higher.  We discussed this quite a bit at Grok over the years. We use a value of 21 in the OPF/Grok.  The reason for this is that you need a sufficiently high number of bits on to have columns with a solid match and really be able to discriminate inputs. If you used a value of 3 and just one field, there would be tons of columns with overlap=3 and the winner would basically be random.  A small shift in the input will cause a large change in the SDR output. With higher w’s, the winners will really match the input well and a small change in the input should cause a small change in the output.