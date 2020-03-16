Some pseudo-code based on the TSDNMAC tool:

```py
# Based on TSDNMAC

import struct

#FIXME: Remove just construct cdb in function (using the proper bytes)
def construct_cdb(a, b, c):
  return struct.pack("<III" % (a, b, c))

def sendAtapiCommand(cmd, cmd_size, buf, buf_size, cmd_flag):
  #FIXME: !!!
  pass

def cmdFCSupport:withBuffer(char *buf):
  cdb = construct_cdb(0x00fc02ff, 0x00000000, 0x00000000)
  return sendAtapiCommand(param_3, cdb, len(cdb), buf, 0, 0)

def cmdInquiry(char *buf):
  cdb = construct_cdb(0x00000012, 0x0060, 0)[0:6]
  return sendAtapiCommand, cdb, len(cdb), buf, 0, 0)

def cmdStartDownload(fw_size, buf_size, char *buf):
  cdb = construct_cdb(0x000100ff, fw_size << 8, 0x00000000)
  return sendAtapiCommand(cdb, len(cdb), buf)

def cmdSupportDownload(char *buf)
  cdb = construct_cdb(0x00ff00ff, 0x00000000, 0x00000000)
  return sendAtapiCommand(cdb, len(cdb), buf)

class app:
  def __init__(self):
    pass
  def downFileName():
    return sys.argv[1]

class NSData:
  def __init__(self):
    self.data = None
  @static
  def dataWithContentsOfFile(path):
    o = NSData()
    o.data = 
    return o
  def length(self):
    return len(self.data)

NSData = NSData()

def downloadBinData(app):

  chunk = bytearray([0x00] * 0xFC00)

  undefined8 local_fc54;  
  int b = (ulonglong)local_fc54 >> 32

  # Load file and get length
  data = open(sys.argv[1], "rb").read() # NSData.dataWithContentsOfFile(app.downFileName())
  data_size = len(data) # data.length()

  progress_step = 90 // _theTotalCmdCnt

  #FIXME: _NSLog(&cf_FileSize:%dprogStep:%fBnkSize:%d,CmdCnt:%d,data_size,progress_step,_theBlockSize,_theTotalCmdCnt);

  # Abort if the file is empty
  if data_size == 0:
    return 6


  if _enableDnFC:
    if cmdFCSupport() == 0:
      return 5

  i = 0
  while i < _theTotalCmdCnt:
    memset(chunk, 0x00, 0xFC00)

    unk_size = _theBlockSize * 1024
    offset = i * unk_size

    chunk_size = data_size - offset

    if i != _theTotalCmdCnt-1:
      chunk_size = unk_size

    subdata = data[offset:offset + chunk_size] # data.subdataWithRange(offset, chunk_size)

    chunk_size = len(subdata) #subdata.length()
    if chunk_size == 0:
      return 6

    chunk = subdata[:chunk_size] #subdata.getBytes(chunk, chunk_size)
    chunk += bytes([0x00] * (0xFC00-len(chunk))) #FIXME: I added this, but is it necessary?


    if i == 0:
      # First block, set pvVar7 to 0

      pvVar7 = 0

    elif i != _theTotalCmdCnt-1:
      # Middle block, set pVar7 to 0xFF

      #FIXME: Feels like this should be behaviour for last block?
      pvVar7 = 0xff

    else:
      # Final block

      # WTF is this? Probably a generic align-towards-zero? but chunk_size is always positive..
      if 0 <= chunk_size:
        pvVar7 = chunk_size # Round down
      else:
        assert(False)
        pvVar7 = chunk_size + 1023 # Round up
      pvVar7 = (pvVar7 // 1024) & 0xff


    #FIXME: Removed a NSLog

    cVar1 = param_1.cmdStartDownload(pvVar7, chunk_size, chunk)
    if cVar1 == 0:
      return 7

    app.downProgress().setDoubleValue(i * progress_step)

    i = i + 1

  return 8
}
```

```c
def checkDownloadEnable():
  char cVar1;
  int iVar2;
  int iVar3;
  undefined4 *puVar4;
  char* pcVar5;
  char *pcVar6;
  char *pcVar7;
  bool bVar8;
  int local_87c;
  int local_878;
  char local_841;
  char local_840;
  undefined2 local_83d;
  undefined local_83b;
  undefined4 local_839;
  undefined4 local_835;
  undefined4 local_831;
  undefined4 local_82d;
  undefined4 local_829;
  undefined4 local_825;
  undefined4 local_821;
  undefined2 local_819;
  undefined local_817;
  undefined2 local_80b;
  undefined4 uStack2048;
  cfstringStruct *pcStack2044;
  undefined4 *puStack2040;
  undefined4 uStack2036;
  undefined4 uStack2032;
  int iStack2028;
  int iStack2024;
  int iStack2020;
  undefined4 uStack1904;
  cfstringStruct *pcStack1900;
  undefined4 *puStack1896;
  undefined4 *drv_ver;
  undefined2 *puStack1888;
  int iStack1884;
  int iStack1880;
  int iStack1876;
  undefined4 uStack1760;
  undefined4 *puStack1756;
  undefined4 *puStack1752;
  undefined4 local_41;
  undefined4 local_3d;
  undefined4 local_39;
  undefined4 local_35;
  undefined4 local_31;
  undefined4 local_2d;
  undefined local_29;
  undefined2 drv_27_oem;
  undefined local_25;
  undefined4 local_23;
  undefined local_1f;
  undefined2 local_1e;
  
  local_41 = bytesarray([0x00]*10)

  #FIXME: Did I invert the check here?
  #FIXME: 8 bytes needed for local_841?
  cVar1 = cmdSupportDownload((int)&local_841))
  if not cVar1:
    return 3

  if (local_841 == 0) and (local_840 == 6):
    bVar8 = True
    drv_27_oem = local_83d
    local_25 = local_83b
  else:
    bVar8 = False

  cVar1 = cmdInquiry((int)param_3,(int)&local_841, local_87c,local_878))
  if not cVar1:
    return 3;

  drv_ver = &local_23;

  # _NSLog("Inquiry");

  local_29 = 0;
  local_1f = 0;
  local_41 = local_839;
  local_3d = local_835;
  local_39 = local_831;
  local_35 = local_82d;
  local_31 = local_829;
  local_2d = local_825;
  local_23 = local_821;

  if not bVar8:
    drv_27_oem = local_819
    local_25 = local_817

  local_1e = local_80b;

  iVar3 = (drv_ver == b"BOOT\x00")

  #iStack2020 = (int)_enableDnFC; #fc_enable
  #iStack2024 = (int)DAT_000074a4; # fccode[1]
  #iStack2028 = (int)DAT_000074a0._3_1_; #fccode[0]
  #uStack2032 = 0x749a; # oem
  #uStack2036 = 0x749e; # ver
  #puStack2040 = &_fileFwInfo; #inq
  #_NSLog("FILE ]Inq : %s Ver : %s Oem : %s FC Code : %d%d FC_ENABLE: %d\n"	"FILE ]Inq : %s Ver : %s Oem : %s FC Code : %d%d FC_ENABLE: %d\n");

  #iStack1876 = (int)(iVar3 != 0); # boot mode
  #iStack1880 = (int)local_1e._1_1_; # fccode[1]
  #iStack1884 = (int)(char)local_1e; #fccode[0]
  #puStack1888 = &drv_27_oem; # oem
  drv_ver # ver [chcked for BOOT\x00] earlier
  #puStack1896 = &local_41; # inq
  #_NSLog("DRV  ]Inq : %s Ver : %s Oem : %s FC Code : %d%d BOOT_MODE: %d\n"	"DRV  ]Inq : %s Ver : %s Oem : %s FC Code : %d%d BOOT_MODE: %d\n");

  iVar2 = objc_msgSend_stret(0x4f27, &local_1e; 0x74a3;);
  if iVar2 and _enableDnFC:
    return 4;

  iVar2 = objc_msgSend_stret(0x4f53;&local_41;&_fileFwInfo;)
  if iVar2:
    return 1;
  
  iVar2 = objc_msgSend_stret(0x4f6b, &drv_27_oem, 0x749a)
  if iVar2 and !iVar3:
    return 2

  return 0
```