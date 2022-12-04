# Module `exception.system`

## Description

`load exception.system`

This module provides classes to store exception contexts raised by the
[system](system) module.

## Packages

* [[Exception|Package Exception]]

## Enums

### Exception.SystemError.Errno

This enum provides the list of `errno` codes. The effective value of the
error code can depend on the current system.

| Constant | Value | Description |
|----------|-------|-------------|
| [E2BIG](#ExceptionSystemErrorErrnoE2BIG) | `7` | Argument list too long  |
| [EACCES](#ExceptionSystemErrorErrnoEACCES) | `13` | Permission denied  |
| [EADDRINUSE](#ExceptionSystemErrorErrnoEADDRINUSE) | `98` | Address already in use  |
| [EADDRNOTAVAIL](#ExceptionSystemErrorErrnoEADDRNOTAVAIL) | `99` | Cannot assign requested address  |
| [EADV](#ExceptionSystemErrorErrnoEADV) | `68` | Advertise error  |
| [EAFNOSUPPORT](#ExceptionSystemErrorErrnoEAFNOSUPPORT) | `97` | Address family not supported by protocol  |
| [EAGAIN](#ExceptionSystemErrorErrnoEAGAIN) | `11` | Try again  |
| [EALREADY](#ExceptionSystemErrorErrnoEALREADY) | `114` | Operation already in progress  |
| [EBADCOOKIE](#ExceptionSystemErrorErrnoEBADCOOKIE) | `523` | Cookie is stale  |
| [EBADE](#ExceptionSystemErrorErrnoEBADE) | `52` | Invalid exchange  |
| [EBADF](#ExceptionSystemErrorErrnoEBADF) | `9` | Bad file number  |
| [EBADFD](#ExceptionSystemErrorErrnoEBADFD) | `77` | File descriptor in bad state  |
| [EBADHANDLE](#ExceptionSystemErrorErrnoEBADHANDLE) | `521` | Illegal NFS file handle  |
| [EBADMSG](#ExceptionSystemErrorErrnoEBADMSG) | `74` | Not a data message  |
| [EBADR](#ExceptionSystemErrorErrnoEBADR) | `53` | Invalid request descriptor  |
| [EBADRQC](#ExceptionSystemErrorErrnoEBADRQC) | `56` | Invalid request code  |
| [EBADSLT](#ExceptionSystemErrorErrnoEBADSLT) | `57` | Invalid slot  |
| [EBADTYPE](#ExceptionSystemErrorErrnoEBADTYPE) | `527` | Type not supported by server  |
| [EBFONT](#ExceptionSystemErrorErrnoEBFONT) | `59` | Bad font file format  |
| [EBUSY](#ExceptionSystemErrorErrnoEBUSY) | `16` | Device or resource busy  |
| [ECANCELED](#ExceptionSystemErrorErrnoECANCELED) | `125` | Operation Canceled  |
| [ECHILD](#ExceptionSystemErrorErrnoECHILD) | `10` | No child processes  |
| [ECHRNG](#ExceptionSystemErrorErrnoECHRNG) | `44` | Channel number out of range  |
| [ECOMM](#ExceptionSystemErrorErrnoECOMM) | `70` | Communication error on send  |
| [ECONNABORTED](#ExceptionSystemErrorErrnoECONNABORTED) | `103` | Software caused connection abort  |
| [ECONNREFUSED](#ExceptionSystemErrorErrnoECONNREFUSED) | `111` | Connection refused  |
| [ECONNRESET](#ExceptionSystemErrorErrnoECONNRESET) | `104` | Connection reset by peer  |
| [EDEADLK](#ExceptionSystemErrorErrnoEDEADLK) | `35` | Resource deadlock would occur  |
| [EDESTADDRREQ](#ExceptionSystemErrorErrnoEDESTADDRREQ) | `89` | Destination address required  |
| [EDOM](#ExceptionSystemErrorErrnoEDOM) | `33` | Math argument out of domain of func  |
| [EDOTDOT](#ExceptionSystemErrorErrnoEDOTDOT) | `73` | RFS specific error  |
| [EDQUOT](#ExceptionSystemErrorErrnoEDQUOT) | `122` | Quota exceeded  |
| [EEXIST](#ExceptionSystemErrorErrnoEEXIST) | `17` | File exists  |
| [EFAULT](#ExceptionSystemErrorErrnoEFAULT) | `14` | Bad address  |
| [EFBIG](#ExceptionSystemErrorErrnoEFBIG) | `27` | File too large  |
| [EHOSTDOWN](#ExceptionSystemErrorErrnoEHOSTDOWN) | `112` | Host is down  |
| [EHOSTUNREACH](#ExceptionSystemErrorErrnoEHOSTUNREACH) | `113` | No route to host  |
| [EHWPOISON](#ExceptionSystemErrorErrnoEHWPOISON) | `133` | Memory page has hardware error  |
| [EIDRM](#ExceptionSystemErrorErrnoEIDRM) | `43` | Identifier removed  |
| [EILSEQ](#ExceptionSystemErrorErrnoEILSEQ) | `84` | Illegal byte sequence  |
| [EINPROGRESS](#ExceptionSystemErrorErrnoEINPROGRESS) | `115` | Operation now in progress  |
| [EINTR](#ExceptionSystemErrorErrnoEINTR) | `4` | Interrupted system call  |
| [EINVAL](#ExceptionSystemErrorErrnoEINVAL) | `22` | Invalid argument  |
| [EIO](#ExceptionSystemErrorErrnoEIO) | `5` | I/O error  |
| [EIOCBQUEUED](#ExceptionSystemErrorErrnoEIOCBQUEUED) | `529` | iocb queued, will get completion event  |
| [EIOCBRETRY](#ExceptionSystemErrorErrnoEIOCBRETRY) | `530` | iocb queued, will trigger a retry  |
| [EISCONN](#ExceptionSystemErrorErrnoEISCONN) | `106` | Transport endpoint is already connected  |
| [EISDIR](#ExceptionSystemErrorErrnoEISDIR) | `21` | Is a directory  |
| [EISNAM](#ExceptionSystemErrorErrnoEISNAM) | `120` | Is a named type file  |
| [EJUKEBOX](#ExceptionSystemErrorErrnoEJUKEBOX) | `528` | Request initiated, but will not complete before timeout  |
| [EKEYEXPIRED](#ExceptionSystemErrorErrnoEKEYEXPIRED) | `127` | Key has expired  |
| [EKEYREJECTED](#ExceptionSystemErrorErrnoEKEYREJECTED) | `129` | Key was rejected by service  |
| [EKEYREVOKED](#ExceptionSystemErrorErrnoEKEYREVOKED) | `128` | Key has been revoked  |
| [EL2HLT](#ExceptionSystemErrorErrnoEL2HLT) | `51` | Level 2 halted  |
| [EL2NSYNC](#ExceptionSystemErrorErrnoEL2NSYNC) | `45` | Level 2 not synchronized  |
| [EL3HLT](#ExceptionSystemErrorErrnoEL3HLT) | `46` | Level 3 halted  |
| [EL3RST](#ExceptionSystemErrorErrnoEL3RST) | `47` | Level 3 reset  |
| [ELIBACC](#ExceptionSystemErrorErrnoELIBACC) | `79` | Can not access a needed shared library  |
| [ELIBBAD](#ExceptionSystemErrorErrnoELIBBAD) | `80` | Accessing a corrupted shared library  |
| [ELIBEXEC](#ExceptionSystemErrorErrnoELIBEXEC) | `83` | Cannot exec a shared library directly  |
| [ELIBMAX](#ExceptionSystemErrorErrnoELIBMAX) | `82` | Attempting to link in too many shared libraries  |
| [ELIBSCN](#ExceptionSystemErrorErrnoELIBSCN) | `81` | lib section in a.out corrupted  |
| [ELNRNG](#ExceptionSystemErrorErrnoELNRNG) | `48` | Link number out of range  |
| [ELOOP](#ExceptionSystemErrorErrnoELOOP) | `40` | Too many symbolic links encountered  |
| [EMEDIUMTYPE](#ExceptionSystemErrorErrnoEMEDIUMTYPE) | `124` | Wrong medium type  |
| [EMFILE](#ExceptionSystemErrorErrnoEMFILE) | `24` | Too many open files  |
| [EMLINK](#ExceptionSystemErrorErrnoEMLINK) | `31` | Too many links  |
| [EMSGSIZE](#ExceptionSystemErrorErrnoEMSGSIZE) | `90` | Message too long  |
| [EMULTIHOP](#ExceptionSystemErrorErrnoEMULTIHOP) | `72` | Multihop attempted  |
| [ENAMETOOLONG](#ExceptionSystemErrorErrnoENAMETOOLONG) | `36` | File name too long  |
| [ENAVAIL](#ExceptionSystemErrorErrnoENAVAIL) | `119` | No XENIX semaphores available  |
| [ENETDOWN](#ExceptionSystemErrorErrnoENETDOWN) | `100` | Network is down  |
| [ENETRESET](#ExceptionSystemErrorErrnoENETRESET) | `102` | Network dropped connection because of reset  |
| [ENETUNREACH](#ExceptionSystemErrorErrnoENETUNREACH) | `101` | Network is unreachable  |
| [ENFILE](#ExceptionSystemErrorErrnoENFILE) | `23` | File table overflow  |
| [ENOANO](#ExceptionSystemErrorErrnoENOANO) | `55` | No anode  |
| [ENOBUFS](#ExceptionSystemErrorErrnoENOBUFS) | `105` | No buffer space available  |
| [ENOCSI](#ExceptionSystemErrorErrnoENOCSI) | `50` | No CSI structure available  |
| [ENODATA](#ExceptionSystemErrorErrnoENODATA) | `61` | No data available  |
| [ENODEV](#ExceptionSystemErrorErrnoENODEV) | `19` | No such device  |
| [ENOENT](#ExceptionSystemErrorErrnoENOENT) | `2` | No such file or directory  |
| [ENOEXEC](#ExceptionSystemErrorErrnoENOEXEC) | `8` | Exec format error  |
| [ENOIOCTLCMD](#ExceptionSystemErrorErrnoENOIOCTLCMD) | `515` | No ioctl command  |
| [ENOKEY](#ExceptionSystemErrorErrnoENOKEY) | `126` | Required key not available  |
| [ENOLCK](#ExceptionSystemErrorErrnoENOLCK) | `37` | No record locks available  |
| [ENOLINK](#ExceptionSystemErrorErrnoENOLINK) | `67` | Link has been severed  |
| [ENOMEDIUM](#ExceptionSystemErrorErrnoENOMEDIUM) | `123` | No medium found  |
| [ENOMEM](#ExceptionSystemErrorErrnoENOMEM) | `12` | Out of memory  |
| [ENOMSG](#ExceptionSystemErrorErrnoENOMSG) | `42` | No message of desired type  |
| [ENONET](#ExceptionSystemErrorErrnoENONET) | `64` | Machine is not on the network  |
| [ENOPKG](#ExceptionSystemErrorErrnoENOPKG) | `65` | Package not installed  |
| [ENOPROTOOPT](#ExceptionSystemErrorErrnoENOPROTOOPT) | `92` | Protocol not available  |
| [ENOSPC](#ExceptionSystemErrorErrnoENOSPC) | `28` | No space left on device  |
| [ENOSR](#ExceptionSystemErrorErrnoENOSR) | `63` | Out of streams resources  |
| [ENOSTR](#ExceptionSystemErrorErrnoENOSTR) | `60` | Device not a stream  |
| [ENOSYS](#ExceptionSystemErrorErrnoENOSYS) | `38` | Function not implemented  |
| [ENOTBLK](#ExceptionSystemErrorErrnoENOTBLK) | `15` | Block device required  |
| [ENOTCONN](#ExceptionSystemErrorErrnoENOTCONN) | `107` | Transport endpoint is not connected  |
| [ENOTDIR](#ExceptionSystemErrorErrnoENOTDIR) | `20` | Not a directory  |
| [ENOTEMPTY](#ExceptionSystemErrorErrnoENOTEMPTY) | `39` | Directory not empty  |
| [ENOTNAM](#ExceptionSystemErrorErrnoENOTNAM) | `118` | Not a XENIX named type file  |
| [ENOTRECOVERABLE](#ExceptionSystemErrorErrnoENOTRECOVERABLE) | `131` | State not recoverable  |
| [ENOTSOCK](#ExceptionSystemErrorErrnoENOTSOCK) | `88` | Socket operation on non-socket  |
| [ENOTSUPP](#ExceptionSystemErrorErrnoENOTSUPP) | `524` | Operation is not supported  |
| [ENOTSYNC](#ExceptionSystemErrorErrnoENOTSYNC) | `522` | Update synchronization mismatch  |
| [ENOTTY](#ExceptionSystemErrorErrnoENOTTY) | `25` | Not a typewriter  |
| [ENOTUNIQ](#ExceptionSystemErrorErrnoENOTUNIQ) | `76` | Name not unique on network  |
| [ENXIO](#ExceptionSystemErrorErrnoENXIO) | `6` | No such device or address  |
| [EOPNOTSUPP](#ExceptionSystemErrorErrnoEOPNOTSUPP) | `95` | Operation not supported on transport endpoint  |
| [EOVERFLOW](#ExceptionSystemErrorErrnoEOVERFLOW) | `75` | Value too large for defined data type  |
| [EOWNERDEAD](#ExceptionSystemErrorErrnoEOWNERDEAD) | `130` | Owner died  |
| [EPERM](#ExceptionSystemErrorErrnoEPERM) | `1` | Operation not permitted  |
| [EPFNOSUPPORT](#ExceptionSystemErrorErrnoEPFNOSUPPORT) | `96` | Protocol family not supported  |
| [EPIPE](#ExceptionSystemErrorErrnoEPIPE) | `32` | Broken pipe  |
| [EPROTO](#ExceptionSystemErrorErrnoEPROTO) | `71` | Protocol error  |
| [EPROTONOSUPPORT](#ExceptionSystemErrorErrnoEPROTONOSUPPORT) | `93` | Protocol not supported  |
| [EPROTOTYPE](#ExceptionSystemErrorErrnoEPROTOTYPE) | `91` | Protocol wrong type for socket  |
| [ERANGE](#ExceptionSystemErrorErrnoERANGE) | `34` | Math result not representable  |
| [EREMCHG](#ExceptionSystemErrorErrnoEREMCHG) | `78` | Remote address changed  |
| [EREMOTE](#ExceptionSystemErrorErrnoEREMOTE) | `66` | Object is remote  |
| [EREMOTEIO](#ExceptionSystemErrorErrnoEREMOTEIO) | `121` | Remote I/O error  |
| [ERESTART](#ExceptionSystemErrorErrnoERESTART) | `85` | Interrupted system call should be restarted  |
| [ERESTARTNOHAND](#ExceptionSystemErrorErrnoERESTARTNOHAND) | `514` | restart if no handler..  |
| [ERESTARTNOINTR](#ExceptionSystemErrorErrnoERESTARTNOINTR) | `513` |    |
| [ERESTARTSYS](#ExceptionSystemErrorErrnoERESTARTSYS) | `512` |    |
| [ERESTART_RESTARTBLOCK](#ExceptionSystemErrorErrnoERESTART_RESTARTBLOCK) | `516` | restart by calling sys_restart_syscall  |
| [ERFKILL](#ExceptionSystemErrorErrnoERFKILL) | `132` | Operation not possible due to RF-kill  |
| [EROFS](#ExceptionSystemErrorErrnoEROFS) | `30` | Read-only file system  |
| [ESERVERFAULT](#ExceptionSystemErrorErrnoESERVERFAULT) | `526` | An untranslatable error occurred  |
| [ESHUTDOWN](#ExceptionSystemErrorErrnoESHUTDOWN) | `108` | Cannot send after transport endpoint shutdown  |
| [ESOCKTNOSUPPORT](#ExceptionSystemErrorErrnoESOCKTNOSUPPORT) | `94` | Socket type not supported  |
| [ESPIPE](#ExceptionSystemErrorErrnoESPIPE) | `29` | Illegal seek  |
| [ESRCH](#ExceptionSystemErrorErrnoESRCH) | `3` | No such process  |
| [ESRMNT](#ExceptionSystemErrorErrnoESRMNT) | `69` | Srmount error  |
| [ESTALE](#ExceptionSystemErrorErrnoESTALE) | `116` | Stale NFS file handle  |
| [ESTRPIPE](#ExceptionSystemErrorErrnoESTRPIPE) | `86` | Streams pipe error  |
| [ETIME](#ExceptionSystemErrorErrnoETIME) | `62` | Timer expired  |
| [ETIMEDOUT](#ExceptionSystemErrorErrnoETIMEDOUT) | `110` | Connection timed out  |
| [ETOOMANYREFS](#ExceptionSystemErrorErrnoETOOMANYREFS) | `109` | Too many references: cannot splice  |
| [ETOOSMALL](#ExceptionSystemErrorErrnoETOOSMALL) | `525` | Buffer or request is too small  |
| [ETXTBSY](#ExceptionSystemErrorErrnoETXTBSY) | `26` | Text file busy  |
| [EUCLEAN](#ExceptionSystemErrorErrnoEUCLEAN) | `117` | Structure needs cleaning  |
| [EUNATCH](#ExceptionSystemErrorErrnoEUNATCH) | `49` | Protocol driver not attached  |
| [EUSERS](#ExceptionSystemErrorErrnoEUSERS) | `87` | Too many users  |
| [EWOULDBLOCK](#ExceptionSystemErrorErrnoEWOULDBLOCK) | `11` | Operation would block  |
| [EXDEV](#ExceptionSystemErrorErrnoEXDEV) | `18` | Cross-device link  |
| [EXFULL](#ExceptionSystemErrorErrnoEXFULL) | `54` | Exchange full  |

## Classes

### Exception.SystemError

This class provides the context of an exception raised by the system.

#### Inherits

* [Exception.Exception](exception.exception#ExceptionException)

#### Public members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `enum` | [Errno](#ExceptionSystemErrorErrno) | This enum provides the list of `errno` codes. The effective value of the error ... |
| `const`  | [getDescription](#ExceptionSystemErrorgetDescription) | Returns the error description.  |
| `const`  | [getErrno](#ExceptionSystemErrorgetErrno) | Returns the error identifier.  |
| `const`  | [getObject](#ExceptionSystemErrorgetObject) | Returns the object that raised the error or `none` if not specified.  |
| `const`  | [new](#ExceptionSystemErrornew) | Creates a new context initialized to the last encountred error.  |
| `const`  | [toString](#ExceptionSystemErrortoString) | Returns the exception informations as a string.  |

#### Private members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `final` `%`  | [errno](#ExceptionSystemErrorerrno) | Internal error identifier.  |
| `@` `const`  | [g_lib](#ExceptionSystemErrorg_lib) | Global library handle.  |
| `final` `%`  | [object](#ExceptionSystemErrorobject) | Internal involved object.  |



## Descriptions

### Exception.SystemError.Errno.E2BIG

`7`

Argument list too long

### Exception.SystemError.Errno.EACCES

`13`

Permission denied

### Exception.SystemError.Errno.EADDRINUSE

`98`

Address already in use

### Exception.SystemError.Errno.EADDRNOTAVAIL

`99`

Cannot assign requested address

### Exception.SystemError.Errno.EADV

`68`

Advertise error

### Exception.SystemError.Errno.EAFNOSUPPORT

`97`

Address family not supported by protocol

### Exception.SystemError.Errno.EAGAIN

`11`

Try again

### Exception.SystemError.Errno.EALREADY

`114`

Operation already in progress

### Exception.SystemError.Errno.EBADCOOKIE

`523`

Cookie is stale

### Exception.SystemError.Errno.EBADE

`52`

Invalid exchange

### Exception.SystemError.Errno.EBADF

`9`

Bad file number

### Exception.SystemError.Errno.EBADFD

`77`

File descriptor in bad state

### Exception.SystemError.Errno.EBADHANDLE

`521`

Illegal NFS file handle

### Exception.SystemError.Errno.EBADMSG

`74`

Not a data message

### Exception.SystemError.Errno.EBADR

`53`

Invalid request descriptor

### Exception.SystemError.Errno.EBADRQC

`56`

Invalid request code

### Exception.SystemError.Errno.EBADSLT

`57`

Invalid slot

### Exception.SystemError.Errno.EBADTYPE

`527`

Type not supported by server

### Exception.SystemError.Errno.EBFONT

`59`

Bad font file format

### Exception.SystemError.Errno.EBUSY

`16`

Device or resource busy

### Exception.SystemError.Errno.ECANCELED

`125`

Operation Canceled

### Exception.SystemError.Errno.ECHILD

`10`

No child processes

### Exception.SystemError.Errno.ECHRNG

`44`

Channel number out of range

### Exception.SystemError.Errno.ECOMM

`70`

Communication error on send

### Exception.SystemError.Errno.ECONNABORTED

`103`

Software caused connection abort

### Exception.SystemError.Errno.ECONNREFUSED

`111`

Connection refused

### Exception.SystemError.Errno.ECONNRESET

`104`

Connection reset by peer

### Exception.SystemError.Errno.EDEADLK

`35`

Resource deadlock would occur

### Exception.SystemError.Errno.EDESTADDRREQ

`89`

Destination address required

### Exception.SystemError.Errno.EDOM

`33`

Math argument out of domain of func

### Exception.SystemError.Errno.EDOTDOT

`73`

RFS specific error

### Exception.SystemError.Errno.EDQUOT

`122`

Quota exceeded

### Exception.SystemError.Errno.EEXIST

`17`

File exists

### Exception.SystemError.Errno.EFAULT

`14`

Bad address

### Exception.SystemError.Errno.EFBIG

`27`

File too large

### Exception.SystemError.Errno.EHOSTDOWN

`112`

Host is down

### Exception.SystemError.Errno.EHOSTUNREACH

`113`

No route to host

### Exception.SystemError.Errno.EHWPOISON

`133`

Memory page has hardware error

### Exception.SystemError.Errno.EIDRM

`43`

Identifier removed

### Exception.SystemError.Errno.EILSEQ

`84`

Illegal byte sequence

### Exception.SystemError.Errno.EINPROGRESS

`115`

Operation now in progress

### Exception.SystemError.Errno.EINTR

`4`

Interrupted system call

### Exception.SystemError.Errno.EINVAL

`22`

Invalid argument

### Exception.SystemError.Errno.EIO

`5`

I/O error

### Exception.SystemError.Errno.EIOCBQUEUED

`529`

iocb queued, will get completion event

### Exception.SystemError.Errno.EIOCBRETRY

`530`

iocb queued, will trigger a retry

### Exception.SystemError.Errno.EISCONN

`106`

Transport endpoint is already connected

### Exception.SystemError.Errno.EISDIR

`21`

Is a directory

### Exception.SystemError.Errno.EISNAM

`120`

Is a named type file

### Exception.SystemError.Errno.EJUKEBOX

`528`

Request initiated, but will not complete before timeout

### Exception.SystemError.Errno.EKEYEXPIRED

`127`

Key has expired

### Exception.SystemError.Errno.EKEYREJECTED

`129`

Key was rejected by service

### Exception.SystemError.Errno.EKEYREVOKED

`128`

Key has been revoked

### Exception.SystemError.Errno.EL2HLT

`51`

Level 2 halted

### Exception.SystemError.Errno.EL2NSYNC

`45`

Level 2 not synchronized

### Exception.SystemError.Errno.EL3HLT

`46`

Level 3 halted

### Exception.SystemError.Errno.EL3RST

`47`

Level 3 reset

### Exception.SystemError.Errno.ELIBACC

`79`

Can not access a needed shared library

### Exception.SystemError.Errno.ELIBBAD

`80`

Accessing a corrupted shared library

### Exception.SystemError.Errno.ELIBEXEC

`83`

Cannot exec a shared library directly

### Exception.SystemError.Errno.ELIBMAX

`82`

Attempting to link in too many shared libraries

### Exception.SystemError.Errno.ELIBSCN

`81`

lib section in a.out corrupted

### Exception.SystemError.Errno.ELNRNG

`48`

Link number out of range

### Exception.SystemError.Errno.ELOOP

`40`

Too many symbolic links encountered

### Exception.SystemError.Errno.EMEDIUMTYPE

`124`

Wrong medium type

### Exception.SystemError.Errno.EMFILE

`24`

Too many open files

### Exception.SystemError.Errno.EMLINK

`31`

Too many links

### Exception.SystemError.Errno.EMSGSIZE

`90`

Message too long

### Exception.SystemError.Errno.EMULTIHOP

`72`

Multihop attempted

### Exception.SystemError.Errno.ENAMETOOLONG

`36`

File name too long

### Exception.SystemError.Errno.ENAVAIL

`119`

No XENIX semaphores available

### Exception.SystemError.Errno.ENETDOWN

`100`

Network is down

### Exception.SystemError.Errno.ENETRESET

`102`

Network dropped connection because of reset

### Exception.SystemError.Errno.ENETUNREACH

`101`

Network is unreachable

### Exception.SystemError.Errno.ENFILE

`23`

File table overflow

### Exception.SystemError.Errno.ENOANO

`55`

No anode

### Exception.SystemError.Errno.ENOBUFS

`105`

No buffer space available

### Exception.SystemError.Errno.ENOCSI

`50`

No CSI structure available

### Exception.SystemError.Errno.ENODATA

`61`

No data available

### Exception.SystemError.Errno.ENODEV

`19`

No such device

### Exception.SystemError.Errno.ENOENT

`2`

No such file or directory

### Exception.SystemError.Errno.ENOEXEC

`8`

Exec format error

### Exception.SystemError.Errno.ENOIOCTLCMD

`515`

No ioctl command

### Exception.SystemError.Errno.ENOKEY

`126`

Required key not available

### Exception.SystemError.Errno.ENOLCK

`37`

No record locks available

### Exception.SystemError.Errno.ENOLINK

`67`

Link has been severed

### Exception.SystemError.Errno.ENOMEDIUM

`123`

No medium found

### Exception.SystemError.Errno.ENOMEM

`12`

Out of memory

### Exception.SystemError.Errno.ENOMSG

`42`

No message of desired type

### Exception.SystemError.Errno.ENONET

`64`

Machine is not on the network

### Exception.SystemError.Errno.ENOPKG

`65`

Package not installed

### Exception.SystemError.Errno.ENOPROTOOPT

`92`

Protocol not available

### Exception.SystemError.Errno.ENOSPC

`28`

No space left on device

### Exception.SystemError.Errno.ENOSR

`63`

Out of streams resources

### Exception.SystemError.Errno.ENOSTR

`60`

Device not a stream

### Exception.SystemError.Errno.ENOSYS

`38`

Function not implemented

### Exception.SystemError.Errno.ENOTBLK

`15`

Block device required

### Exception.SystemError.Errno.ENOTCONN

`107`

Transport endpoint is not connected

### Exception.SystemError.Errno.ENOTDIR

`20`

Not a directory

### Exception.SystemError.Errno.ENOTEMPTY

`39`

Directory not empty

### Exception.SystemError.Errno.ENOTNAM

`118`

Not a XENIX named type file

### Exception.SystemError.Errno.ENOTRECOVERABLE

`131`

State not recoverable

### Exception.SystemError.Errno.ENOTSOCK

`88`

Socket operation on non-socket

### Exception.SystemError.Errno.ENOTSUPP

`524`

Operation is not supported

### Exception.SystemError.Errno.ENOTSYNC

`522`

Update synchronization mismatch

### Exception.SystemError.Errno.ENOTTY

`25`

Not a typewriter

### Exception.SystemError.Errno.ENOTUNIQ

`76`

Name not unique on network

### Exception.SystemError.Errno.ENXIO

`6`

No such device or address

### Exception.SystemError.Errno.EOPNOTSUPP

`95`

Operation not supported on transport endpoint

### Exception.SystemError.Errno.EOVERFLOW

`75`

Value too large for defined data type

### Exception.SystemError.Errno.EOWNERDEAD

`130`

Owner died

### Exception.SystemError.Errno.EPERM

`1`

Operation not permitted

### Exception.SystemError.Errno.EPFNOSUPPORT

`96`

Protocol family not supported

### Exception.SystemError.Errno.EPIPE

`32`

Broken pipe

### Exception.SystemError.Errno.EPROTO

`71`

Protocol error

### Exception.SystemError.Errno.EPROTONOSUPPORT

`93`

Protocol not supported

### Exception.SystemError.Errno.EPROTOTYPE

`91`

Protocol wrong type for socket

### Exception.SystemError.Errno.ERANGE

`34`

Math result not representable

### Exception.SystemError.Errno.EREMCHG

`78`

Remote address changed

### Exception.SystemError.Errno.EREMOTE

`66`

Object is remote

### Exception.SystemError.Errno.EREMOTEIO

`121`

Remote I/O error

### Exception.SystemError.Errno.ERESTART

`85`

Interrupted system call should be restarted

### Exception.SystemError.Errno.ERESTARTNOHAND

`514`

restart if no handler..

### Exception.SystemError.Errno.ERESTARTNOINTR

`513`

 

### Exception.SystemError.Errno.ERESTARTSYS

`512`

 

### Exception.SystemError.Errno.ERESTART_RESTARTBLOCK

`516`

restart by calling sys_restart_syscall

### Exception.SystemError.Errno.ERFKILL

`132`

Operation not possible due to RF-kill

### Exception.SystemError.Errno.EROFS

`30`

Read-only file system

### Exception.SystemError.Errno.ESERVERFAULT

`526`

An untranslatable error occurred

### Exception.SystemError.Errno.ESHUTDOWN

`108`

Cannot send after transport endpoint shutdown

### Exception.SystemError.Errno.ESOCKTNOSUPPORT

`94`

Socket type not supported

### Exception.SystemError.Errno.ESPIPE

`29`

Illegal seek

### Exception.SystemError.Errno.ESRCH

`3`

No such process

### Exception.SystemError.Errno.ESRMNT

`69`

Srmount error

### Exception.SystemError.Errno.ESTALE

`116`

Stale NFS file handle

### Exception.SystemError.Errno.ESTRPIPE

`86`

Streams pipe error

### Exception.SystemError.Errno.ETIME

`62`

Timer expired

### Exception.SystemError.Errno.ETIMEDOUT

`110`

Connection timed out

### Exception.SystemError.Errno.ETOOMANYREFS

`109`

Too many references: cannot splice

### Exception.SystemError.Errno.ETOOSMALL

`525`

Buffer or request is too small

### Exception.SystemError.Errno.ETXTBSY

`26`

Text file busy

### Exception.SystemError.Errno.EUCLEAN

`117`

Structure needs cleaning

### Exception.SystemError.Errno.EUNATCH

`49`

Protocol driver not attached

### Exception.SystemError.Errno.EUSERS

`87`

Too many users

### Exception.SystemError.Errno.EWOULDBLOCK

`11`

Operation would block

### Exception.SystemError.Errno.EXDEV

`18`

Cross-device link

### Exception.SystemError.Errno.EXFULL

`54`

Exchange full

### Exception.SystemError.errno

`none`

Internal error identifier.

### Exception.SystemError.g_lib

`lib ('libmint-system')`

Global library handle.

### Exception.SystemError.getDescription

`def (const self)`

Returns the error description.

### Exception.SystemError.getErrno

`def (const self)`

Returns the error identifier.

### Exception.SystemError.getObject

`def (const self)`

Returns the object that raised the error or `none` if not specified.

### Exception.SystemError.new

`def (self)`

Creates a new context initialized to the last encountred error.

`def (self, errno)`

Creates a new context. The `errno` parameter must be an instance of
[Exception.SystemError.Errno](exception.system#ExceptionSystemErrorErrno) describing the error.

`def (self, errno, % object)`

Creates a new context. The `errno` parameter must be an instance of
[Exception.SystemError.Errno](exception.system#ExceptionSystemErrorErrno) describing the error. The `object` parameter
is the object that raised the error.

### Exception.SystemError.object

`none`

Internal involved object.

### Exception.SystemError.toString

`def (const self)`

Returns the exception informations as a string.

