# Module

`load system.mutex`



# Packages

* [[System|Package System]]

# Enums

## System.Mutex.Type



| Constant | Value | Description |
|----------|-------|-------------|
| [normal](#SystemMutexTypenormal) | `0` |  |
| [recursive](#SystemMutexTyperecursive) | `1` |  |


# Classes

## System.Mutex



### Members

| Modifiers | Member | Description |
|-----------|--------|-------------|
| `+` `enum` | [Type](#SystemMutexType) |  |
| `-` `@`  | [g_lib](#SystemMutexg_lib) |  |
| `+`  | [getType](#SystemMutexgetType) |  |
| `+`  | [lock](#SystemMutexlock) |  |
| `+`  | [new](#SystemMutexnew) |  |
| `-`  | [obj](#SystemMutexobj) |  |
| `+`  | [tryLock](#SystemMutextryLock) |  |
| `-`  | [type](#SystemMutextype) |  |
| `+`  | [unlock](#SystemMutexunlock) |  |


# Descriptions

## System.Mutex.Type.normal

`0`



## System.Mutex.Type.recursive

`1`



## System.Mutex.g_lib

`lib ('libmint-system')`



## System.Mutex.getType

`def (self)`



## System.Mutex.lock

`def (self)`



## System.Mutex.new

`def (self, type = Mutex.Type.normal)`



## System.Mutex.obj

`null`



## System.Mutex.tryLock

`def (self)`



## System.Mutex.type

`null`



## System.Mutex.unlock

`def (self)`



