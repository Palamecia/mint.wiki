# Module

`load exception.system`


This module provides classes to store exception contexts raised by the
[system](system) module.


# Enums

## SystemError.Errno


This enum provides the list of `errno` codes.


| Constant | Value | Description |
|----------|-------|-------------|
| [E2BIG](#SystemErrorErrnoE2BIG) | `7` | Arg list too long |
| [EACCES](#SystemErrorErrnoEACCES) | `13` | Permission denied |
| [EADDRINUSE](#SystemErrorErrnoEADDRINUSE) | `112` | Address already in use |
| [EADDRNOTAVAIL](#SystemErrorErrnoEADDRNOTAVAIL) | `125` | Address not available |
| [EADV](#SystemErrorErrnoEADV) | `68` | Advertise error |
| [EAFNOSUPPORT](#SystemErrorErrnoEAFNOSUPPORT) | `106` | Address family not supported by protocol family |
| [EAGAIN](#SystemErrorErrnoEAGAIN) | `11` | No more processes |
| [EALREADY](#SystemErrorErrnoEALREADY) | `120` | Socket already connected |
| [EBADE](#SystemErrorErrnoEBADE) | `50` | Invalid exchange |
| [EBADF](#SystemErrorErrnoEBADF) | `9` | Bad file number |
| [EBADFD](#SystemErrorErrnoEBADFD) | `81` | f.d. invalid for this operation |
| [EBADMSG](#SystemErrorErrnoEBADMSG) | `77` | Trying to read unreadable message |
| [EBADR](#SystemErrorErrnoEBADR) | `51` | Invalid request descriptor |
| [EBADRQC](#SystemErrorErrnoEBADRQC) | `54` | Invalid request code |
| [EBADSLT](#SystemErrorErrnoEBADSLT) | `55` | Invalid slot |
| [EBFONT](#SystemErrorErrnoEBFONT) | `57` | Bad font file fmt |
| [EBUSY](#SystemErrorErrnoEBUSY) | `16` | Mount device busy |
| [ECASECLASH](#SystemErrorErrnoECASECLASH) | `137` | Filename exists with different case |
| [ECHILD](#SystemErrorErrnoECHILD) | `10` | No children |
| [ECHRNG](#SystemErrorErrnoECHRNG) | `37` | Channel number out of range |
| [ECOMM](#SystemErrorErrnoECOMM) | `70` | Communication error on send |
| [ECONNABORTED](#SystemErrorErrnoECONNABORTED) | `113` | Connection aborted |
| [ECONNREFUSED](#SystemErrorErrnoECONNREFUSED) | `111` | Connection refused |
| [ECONNRESET](#SystemErrorErrnoECONNRESET) | `104` | Connection reset by peer |
| [EDEADLK](#SystemErrorErrnoEDEADLK) | `45` | Deadlock condition |
| [EDEADLOCK](#SystemErrorErrnoEDEADLOCK) | `56` | File locking deadlock error |
| [EDESTADDRREQ](#SystemErrorErrnoEDESTADDRREQ) | `121` | Destination address required |
| [EDOM](#SystemErrorErrnoEDOM) | `33` | Math arg out of domain of func |
| [EDOTDOT](#SystemErrorErrnoEDOTDOT) | `76` | Cross mount point (not really error) |
| [EDQUOT](#SystemErrorErrnoEDQUOT) | `132` |  |
| [EEXIST](#SystemErrorErrnoEEXIST) | `17` | File exists |
| [EFAULT](#SystemErrorErrnoEFAULT) | `14` | Bad address |
| [EFBIG](#SystemErrorErrnoEFBIG) | `27` | File too large |
| [EFTYPE](#SystemErrorErrnoEFTYPE) | `79` | Inappropriate file type or format |
| [EHOSTDOWN](#SystemErrorErrnoEHOSTDOWN) | `117` | Host is down |
| [EHOSTUNREACH](#SystemErrorErrnoEHOSTUNREACH) | `118` | Host is unreachable |
| [EIDRM](#SystemErrorErrnoEIDRM) | `36` | Identifier removed |
| [EILSEQ](#SystemErrorErrnoEILSEQ) | `138` |  |
| [EINPROGRESS](#SystemErrorErrnoEINPROGRESS) | `119` | Connection already in progress |
| [EINTR](#SystemErrorErrnoEINTR) | `4` | Interrupted system call |
| [EINVAL](#SystemErrorErrnoEINVAL) | `22` | Invalid argument |
| [EIO](#SystemErrorErrnoEIO) | `5` | I/O error |
| [EISCONN](#SystemErrorErrnoEISCONN) | `127` | Socket is already connected |
| [EISDIR](#SystemErrorErrnoEISDIR) | `21` | Is a directory |
| [EL2HLT](#SystemErrorErrnoEL2HLT) | `44` | Level 2 halted |
| [EL2NSYNC](#SystemErrorErrnoEL2NSYNC) | `38` | Level 2 not synchronized |
| [EL3HLT](#SystemErrorErrnoEL3HLT) | `39` | Level 3 halted |
| [EL3RST](#SystemErrorErrnoEL3RST) | `40` | Level 3 reset |
| [ELBIN](#SystemErrorErrnoELBIN) | `75` | Inode is remote (not really error) |
| [ELIBACC](#SystemErrorErrnoELIBACC) | `83` | Can't access a needed shared lib |
| [ELIBBAD](#SystemErrorErrnoELIBBAD) | `84` | Accessing a corrupted shared lib |
| [ELIBEXEC](#SystemErrorErrnoELIBEXEC) | `87` | Attempting to exec a shared library |
| [ELIBMAX](#SystemErrorErrnoELIBMAX) | `86` | Attempting to link in too many libs |
| [ELIBSCN](#SystemErrorErrnoELIBSCN) | `85` | .lib section in a.out corrupted |
| [ELNRNG](#SystemErrorErrnoELNRNG) | `41` | Link number out of range |
| [ELOOP](#SystemErrorErrnoELOOP) | `92` | Too many symbolic links |
| [EMFILE](#SystemErrorErrnoEMFILE) | `24` | Too many open files |
| [EMLINK](#SystemErrorErrnoEMLINK) | `31` | Too many links |
| [EMSGSIZE](#SystemErrorErrnoEMSGSIZE) | `122` | Message too long |
| [EMULTIHOP](#SystemErrorErrnoEMULTIHOP) | `74` | Multihop attempted |
| [ENAMETOOLONG](#SystemErrorErrnoENAMETOOLONG) | `91` | File or path name too long |
| [ENETDOWN](#SystemErrorErrnoENETDOWN) | `115` | Network interface is not configured |
| [ENETRESET](#SystemErrorErrnoENETRESET) | `126` |  |
| [ENETUNREACH](#SystemErrorErrnoENETUNREACH) | `114` | Network is unreachable |
| [ENFILE](#SystemErrorErrnoENFILE) | `23` | Too many open files in system |
| [ENMFILE](#SystemErrorErrnoENMFILE) | `89` | No more files |
| [ENOANO](#SystemErrorErrnoENOANO) | `53` | No anode |
| [ENOBUFS](#SystemErrorErrnoENOBUFS) | `105` | No buffer space available |
| [ENOCSI](#SystemErrorErrnoENOCSI) | `43` | No CSI structure available |
| [ENODATA](#SystemErrorErrnoENODATA) | `61` | No data (for no delay io) |
| [ENODEV](#SystemErrorErrnoENODEV) | `19` | No such device |
| [ENOENT](#SystemErrorErrnoENOENT) | `2` | No such file or directory |
| [ENOEXEC](#SystemErrorErrnoENOEXEC) | `8` | Exec format error |
| [ENOLCK](#SystemErrorErrnoENOLCK) | `46` | No record locks available |
| [ENOLINK](#SystemErrorErrnoENOLINK) | `67` | The link has been severed |
| [ENOMEDIUM](#SystemErrorErrnoENOMEDIUM) | `135` | No medium (in tape drive) |
| [ENOMEM](#SystemErrorErrnoENOMEM) | `12` | Not enough core |
| [ENOMSG](#SystemErrorErrnoENOMSG) | `35` | No message of desired type |
| [ENONET](#SystemErrorErrnoENONET) | `64` | Machine is not on the network |
| [ENOPKG](#SystemErrorErrnoENOPKG) | `65` | Package not installed |
| [ENOPROTOOPT](#SystemErrorErrnoENOPROTOOPT) | `109` | Protocol not available |
| [ENOSHARE](#SystemErrorErrnoENOSHARE) | `136` | No such host or network path |
| [ENOSPC](#SystemErrorErrnoENOSPC) | `28` | No space left on device |
| [ENOSR](#SystemErrorErrnoENOSR) | `63` | Out of streams resources |
| [ENOSTR](#SystemErrorErrnoENOSTR) | `60` | Device not a stream |
| [ENOSYS](#SystemErrorErrnoENOSYS) | `88` | Function not implemented |
| [ENOTBLK](#SystemErrorErrnoENOTBLK) | `15` | Block device required |
| [ENOTCONN](#SystemErrorErrnoENOTCONN) | `128` | Socket is not connected |
| [ENOTDIR](#SystemErrorErrnoENOTDIR) | `20` | Not a directory |
| [ENOTEMPTY](#SystemErrorErrnoENOTEMPTY) | `90` | Directory not empty |
| [ENOTSOCK](#SystemErrorErrnoENOTSOCK) | `108` | Socket operation on non-socket |
| [ENOTSUP](#SystemErrorErrnoENOTSUP) | `134` | Not supported |
| [ENOTTY](#SystemErrorErrnoENOTTY) | `25` | Not a typewriter |
| [ENOTUNIQ](#SystemErrorErrnoENOTUNIQ) | `80` | Given log. name not unique |
| [ENXIO](#SystemErrorErrnoENXIO) | `6` | No such device or address |
| [EOPNOTSUPP](#SystemErrorErrnoEOPNOTSUPP) | `95` | Operation not supported on transport endpoint |
| [EOVERFLOW](#SystemErrorErrnoEOVERFLOW) | `139` | Value too large for defined data type |
| [EPERM](#SystemErrorErrnoEPERM) | `1` | Not super-user |
| [EPFNOSUPPORT](#SystemErrorErrnoEPFNOSUPPORT) | `96` | Protocol family not supported |
| [EPIPE](#SystemErrorErrnoEPIPE) | `32` | Broken pipe |
| [EPROCLIM](#SystemErrorErrnoEPROCLIM) | `130` |  |
| [EPROTO](#SystemErrorErrnoEPROTO) | `71` | Protocol error |
| [EPROTONOSUPPORT](#SystemErrorErrnoEPROTONOSUPPORT) | `123` | Unknown protocol |
| [EPROTOTYPE](#SystemErrorErrnoEPROTOTYPE) | `107` | Protocol wrong type for socket |
| [ERANGE](#SystemErrorErrnoERANGE) | `34` | Math result not representable |
| [EREMCHG](#SystemErrorErrnoEREMCHG) | `82` | Remote address changed |
| [EREMOTE](#SystemErrorErrnoEREMOTE) | `66` | The object is remote |
| [EROFS](#SystemErrorErrnoEROFS) | `30` | Read only file system |
| [ESHUTDOWN](#SystemErrorErrnoESHUTDOWN) | `110` | Can't send after socket shutdown |
| [ESOCKTNOSUPPORT](#SystemErrorErrnoESOCKTNOSUPPORT) | `124` | Socket type not supported |
| [ESPIPE](#SystemErrorErrnoESPIPE) | `29` | Illegal seek |
| [ESRCH](#SystemErrorErrnoESRCH) | `3` | No such process |
| [ESRMNT](#SystemErrorErrnoESRMNT) | `69` | Srmount error |
| [ESTALE](#SystemErrorErrnoESTALE) | `133` |  |
| [ETIME](#SystemErrorErrnoETIME) | `62` | Timer expired |
| [ETIMEDOUT](#SystemErrorErrnoETIMEDOUT) | `116` | Connection timed out |
| [ETOOMANYREFS](#SystemErrorErrnoETOOMANYREFS) | `129` |  |
| [ETXTBSY](#SystemErrorErrnoETXTBSY) | `26` | Text file busy |
| [EUNATCH](#SystemErrorErrnoEUNATCH) | `42` | Protocol driver not attached |
| [EUSERS](#SystemErrorErrnoEUSERS) | `131` |  |
| [EXDEV](#SystemErrorErrnoEXDEV) | `18` | Cross-device link |
| [EXFULL](#SystemErrorErrnoEXFULL) | `52` | Exchange full |


# Classes

## SystemError


This class provides the context of an exception raised by the system.


### Inherits

* [Exception](exception.exception#Exception)

### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [Errno](#SystemErrorErrno) | This enum provides the list of `errno` codes.  |
| `-`  | [errno](#SystemErrorerrno) | Internal error identifier. |
| `-` `@`  | [g_lib](#SystemErrorg_lib) | Global library handle. |
| `+` `const`  | [getDescription](#SystemErrorgetDescription) | Returns the error description.  |
| `+` `const`  | [getErrno](#SystemErrorgetErrno) | Returns the error identifier.  |
| `+` `const`  | [getObject](#SystemErrorgetObject) | Returns the object that raised the error or `none` if not specified.  |
| `+` `const`  | [new](#SystemErrornew) | Creates a new context initialized to the last encountred error.  |
| `-`  | [object](#SystemErrorobject) | Internal involved object. |
| `+` `const`  | [show](#SystemErrorshow) | Prints the exception informations on the error output.  |
| `+` `const`  | [toString](#SystemErrortoString) | Returns the error description.  |


# Descriptions

## SystemError.Errno.E2BIG

`7`

Arg list too long

## SystemError.Errno.EACCES

`13`

Permission denied

## SystemError.Errno.EADDRINUSE

`112`

Address already in use

## SystemError.Errno.EADDRNOTAVAIL

`125`

Address not available

## SystemError.Errno.EADV

`68`

Advertise error

## SystemError.Errno.EAFNOSUPPORT

`106`

Address family not supported by protocol family

## SystemError.Errno.EAGAIN

`11`

No more processes

## SystemError.Errno.EALREADY

`120`

Socket already connected

## SystemError.Errno.EBADE

`50`

Invalid exchange

## SystemError.Errno.EBADF

`9`

Bad file number

## SystemError.Errno.EBADFD

`81`

f.d. invalid for this operation

## SystemError.Errno.EBADMSG

`77`

Trying to read unreadable message

## SystemError.Errno.EBADR

`51`

Invalid request descriptor

## SystemError.Errno.EBADRQC

`54`

Invalid request code

## SystemError.Errno.EBADSLT

`55`

Invalid slot

## SystemError.Errno.EBFONT

`57`

Bad font file fmt

## SystemError.Errno.EBUSY

`16`

Mount device busy

## SystemError.Errno.ECASECLASH

`137`

Filename exists with different case

## SystemError.Errno.ECHILD

`10`

No children

## SystemError.Errno.ECHRNG

`37`

Channel number out of range

## SystemError.Errno.ECOMM

`70`

Communication error on send

## SystemError.Errno.ECONNABORTED

`113`

Connection aborted

## SystemError.Errno.ECONNREFUSED

`111`

Connection refused

## SystemError.Errno.ECONNRESET

`104`

Connection reset by peer

## SystemError.Errno.EDEADLK

`45`

Deadlock condition

## SystemError.Errno.EDEADLOCK

`56`

File locking deadlock error

## SystemError.Errno.EDESTADDRREQ

`121`

Destination address required

## SystemError.Errno.EDOM

`33`

Math arg out of domain of func

## SystemError.Errno.EDOTDOT

`76`

Cross mount point (not really error)

## SystemError.Errno.EDQUOT

`132`



## SystemError.Errno.EEXIST

`17`

File exists

## SystemError.Errno.EFAULT

`14`

Bad address

## SystemError.Errno.EFBIG

`27`

File too large

## SystemError.Errno.EFTYPE

`79`

Inappropriate file type or format

## SystemError.Errno.EHOSTDOWN

`117`

Host is down

## SystemError.Errno.EHOSTUNREACH

`118`

Host is unreachable

## SystemError.Errno.EIDRM

`36`

Identifier removed

## SystemError.Errno.EILSEQ

`138`



## SystemError.Errno.EINPROGRESS

`119`

Connection already in progress

## SystemError.Errno.EINTR

`4`

Interrupted system call

## SystemError.Errno.EINVAL

`22`

Invalid argument

## SystemError.Errno.EIO

`5`

I/O error

## SystemError.Errno.EISCONN

`127`

Socket is already connected

## SystemError.Errno.EISDIR

`21`

Is a directory

## SystemError.Errno.EL2HLT

`44`

Level 2 halted

## SystemError.Errno.EL2NSYNC

`38`

Level 2 not synchronized

## SystemError.Errno.EL3HLT

`39`

Level 3 halted

## SystemError.Errno.EL3RST

`40`

Level 3 reset

## SystemError.Errno.ELBIN

`75`

Inode is remote (not really error)

## SystemError.Errno.ELIBACC

`83`

Can't access a needed shared lib

## SystemError.Errno.ELIBBAD

`84`

Accessing a corrupted shared lib

## SystemError.Errno.ELIBEXEC

`87`

Attempting to exec a shared library

## SystemError.Errno.ELIBMAX

`86`

Attempting to link in too many libs

## SystemError.Errno.ELIBSCN

`85`

.lib section in a.out corrupted

## SystemError.Errno.ELNRNG

`41`

Link number out of range

## SystemError.Errno.ELOOP

`92`

Too many symbolic links

## SystemError.Errno.EMFILE

`24`

Too many open files

## SystemError.Errno.EMLINK

`31`

Too many links

## SystemError.Errno.EMSGSIZE

`122`

Message too long

## SystemError.Errno.EMULTIHOP

`74`

Multihop attempted

## SystemError.Errno.ENAMETOOLONG

`91`

File or path name too long

## SystemError.Errno.ENETDOWN

`115`

Network interface is not configured

## SystemError.Errno.ENETRESET

`126`



## SystemError.Errno.ENETUNREACH

`114`

Network is unreachable

## SystemError.Errno.ENFILE

`23`

Too many open files in system

## SystemError.Errno.ENMFILE

`89`

No more files

## SystemError.Errno.ENOANO

`53`

No anode

## SystemError.Errno.ENOBUFS

`105`

No buffer space available

## SystemError.Errno.ENOCSI

`43`

No CSI structure available

## SystemError.Errno.ENODATA

`61`

No data (for no delay io)

## SystemError.Errno.ENODEV

`19`

No such device

## SystemError.Errno.ENOENT

`2`

No such file or directory

## SystemError.Errno.ENOEXEC

`8`

Exec format error

## SystemError.Errno.ENOLCK

`46`

No record locks available

## SystemError.Errno.ENOLINK

`67`

The link has been severed

## SystemError.Errno.ENOMEDIUM

`135`

No medium (in tape drive)

## SystemError.Errno.ENOMEM

`12`

Not enough core

## SystemError.Errno.ENOMSG

`35`

No message of desired type

## SystemError.Errno.ENONET

`64`

Machine is not on the network

## SystemError.Errno.ENOPKG

`65`

Package not installed

## SystemError.Errno.ENOPROTOOPT

`109`

Protocol not available

## SystemError.Errno.ENOSHARE

`136`

No such host or network path

## SystemError.Errno.ENOSPC

`28`

No space left on device

## SystemError.Errno.ENOSR

`63`

Out of streams resources

## SystemError.Errno.ENOSTR

`60`

Device not a stream

## SystemError.Errno.ENOSYS

`88`

Function not implemented

## SystemError.Errno.ENOTBLK

`15`

Block device required

## SystemError.Errno.ENOTCONN

`128`

Socket is not connected

## SystemError.Errno.ENOTDIR

`20`

Not a directory

## SystemError.Errno.ENOTEMPTY

`90`

Directory not empty

## SystemError.Errno.ENOTSOCK

`108`

Socket operation on non-socket

## SystemError.Errno.ENOTSUP

`134`

Not supported

## SystemError.Errno.ENOTTY

`25`

Not a typewriter

## SystemError.Errno.ENOTUNIQ

`80`

Given log. name not unique

## SystemError.Errno.ENXIO

`6`

No such device or address

## SystemError.Errno.EOPNOTSUPP

`95`

Operation not supported on transport endpoint

## SystemError.Errno.EOVERFLOW

`139`

Value too large for defined data type

## SystemError.Errno.EPERM

`1`

Not super-user

## SystemError.Errno.EPFNOSUPPORT

`96`

Protocol family not supported

## SystemError.Errno.EPIPE

`32`

Broken pipe

## SystemError.Errno.EPROCLIM

`130`



## SystemError.Errno.EPROTO

`71`

Protocol error

## SystemError.Errno.EPROTONOSUPPORT

`123`

Unknown protocol

## SystemError.Errno.EPROTOTYPE

`107`

Protocol wrong type for socket

## SystemError.Errno.ERANGE

`34`

Math result not representable

## SystemError.Errno.EREMCHG

`82`

Remote address changed

## SystemError.Errno.EREMOTE

`66`

The object is remote

## SystemError.Errno.EROFS

`30`

Read only file system

## SystemError.Errno.ESHUTDOWN

`110`

Can't send after socket shutdown

## SystemError.Errno.ESOCKTNOSUPPORT

`124`

Socket type not supported

## SystemError.Errno.ESPIPE

`29`

Illegal seek

## SystemError.Errno.ESRCH

`3`

No such process

## SystemError.Errno.ESRMNT

`69`

Srmount error

## SystemError.Errno.ESTALE

`133`



## SystemError.Errno.ETIME

`62`

Timer expired

## SystemError.Errno.ETIMEDOUT

`116`

Connection timed out

## SystemError.Errno.ETOOMANYREFS

`129`



## SystemError.Errno.ETXTBSY

`26`

Text file busy

## SystemError.Errno.EUNATCH

`42`

Protocol driver not attached

## SystemError.Errno.EUSERS

`131`



## SystemError.Errno.EXDEV

`18`

Cross-device link

## SystemError.Errno.EXFULL

`52`

Exchange full

## SystemError.errno

`none`

Internal error identifier.

## SystemError.g_lib

`lib ('libmint-system')`

Global library handle.

## SystemError.getDescription

`def (const self)`


Returns the error description.


## SystemError.getErrno

`def (const self)`


Returns the error identifier.


## SystemError.getObject

`def (const self)`


Returns the object that raised the error or `none` if not specified.


## SystemError.new

`def (self)`


Creates a new context initialized to the last encountred error.


`def (self, errno)`


Creates a new context. The `errno` parameter must be an instance of
[SystemError.Errno](exception.system#SystemErrorErrno) describing the error.


`def (self, errno, object)`


Creates a new context. The `errno` parameter must be an instance of
[SystemError.Errno](exception.system#SystemErrorErrno) describing the error. The `object` parameter is the
object that raised the error.


## SystemError.object

`none`

Internal involved object.

## SystemError.show

`def (self)`


Prints the exception informations on the error output.


## SystemError.toString

`def (const self)`


Returns the error description.


