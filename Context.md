# Context

## Get and Set Context

```freebasic
#Include "../Core/ZeroMQ.bi"

Dim lpszLibZmqDll As String = "libzmq.dll"

Dim hLibrary As Any Ptr = ZmqDllOpen(lpszLibZmqDll)

If hLibrary > 0 Then
    Dim Context As Any Ptr = ZmqCtxNew(hLibrary)

    Print("Context: " & ZmqCtxGet(hLibrary, Context, ZMQ_MAX_SOCKETS))

    ZmqCtxShutdown(hLibrary, Context)
    ZmqDllClose(hLibrary)
End If
```

## Get and Set Context (ZMQ Wrapper)

```freebasic
#Include "../../Core/Enums.bi"
#Include "../../Core/ZeroMQWrapper.bi"

Dim lpszLibZmqDll As String = "libzmq.dll"

Dim hLibrary As Any Ptr = ZmqDllOpen(lpszLibZmqDll)

If hLibrary > 0 Then
    Dim Context As Any Ptr = ZmqContextRec.NewCtx()

    Print("Context: " & ZmqContextRec.Get(hLibrary, Context, ZMQ_MAX_SOCKETS))

    ZmqContextRec.Shutdown(Context)
    LibZMQWrapper.DllClose()
End If
```