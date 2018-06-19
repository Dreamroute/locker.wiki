#
# A fatal error has been detected by the Java Runtime Environment:
#
#  SIGSEGV (0xb) at pc=0x00007ff53497110c, pid=16261, tid=140690853275392
#
# JRE version: Java(TM) SE Runtime Environment (7.0_80-b15) (build 1.7.0_80-b15)
# Java VM: Java HotSpot(TM) 64-Bit Server VM (24.80-b11 mixed mode linux-amd64 compressed oops)
# Problematic frame:
# V  [libjvm.so+0x52210c]  frame::sender(RegisterMap*) const+0x7c
#
# Failed to write core dump. Core dumps have been disabled. To enable core dumping, try "ulimit -c unlimited" before starting Java again
#
# If you would like to submit a bug report, please visit:
#   http://bugreport.java.com/bugreport/crash.jsp
#

---------------  T H R E A D  ---------------

Current thread (0x00007ff53016d000):  VMThread [stack: 0x00007ff524452000,0x00007ff524553000] [id=16274]

siginfo:si_signo=SIGSEGV: si_errno=0, si_code=1 (SEGV_MAPERR), si_addr=0x0000000600000010

Registers:
RAX=0x0000000600000008, RBX=0x00007ff524551120, RCX=0x00007ff5e4493400, RDX=0x00007ff524550b60
RSP=0x00007ff524550ae0, RBP=0x00007ff524550af0, RSI=0x00007ff4e8014818, RDI=0x00007ff52c7aa360
R8 =0x000000000000000b, R9 =0x0000000000000018, R10=0x0000000000007fe8, R11=0x00007ff4e80004d8
R12=0x00007ff4e8014818, R13=0x00007ff524550b60, R14=0x00007ff524551120, R15=0x00007ff53529f230
RIP=0x00007ff53497110c, EFLAGS=0x0000000000010246, CSGSFS=0x0000000000000033, ERR=0x0000000000000004
  TRAPNO=0x000000000000000e

Top of Stack: (sp=0x00007ff524550ae0)
0x00007ff524550ae0:   00007ff524551120 00007ff4e8014818
0x00007ff524550af0:   00007ff524550b50 00007ff53496db78
0x00007ff524550b00:   00007ff412051b80 00007ff412051b84
0x00007ff524550b10:   0000000000000000 00007ff52d5fe4d0
0x00007ff524550b20:   00007ff4117964d0 00007ff4117964d0
0x00007ff524550b30:   0000000000000102 00007ff4e8014810
0x00007ff524550b40:   00007ff4e8014818 00007ff524550b60
0x00007ff524550b50:   00007ff524551180 00007ff534de8223
0x00007ff524550b60:   00007ff412051c78 00007ff412051c7c
0x00007ff524550b70:   00007ff412051c70 00007ff412051c74
0x00007ff524550b80:   00007ff412051c68 00007ff412051c6c
0x00007ff524550b90:   00007ff412051c60 00007ff412051c64
0x00007ff524550ba0:   00007ff5300fc930 00007ff53523da30
0x00007ff524550bb0:   00007ff4127a6580 00007ff4127a6580
0x00007ff524550bc0:   00007ff412051c48 00007ff412051c4c
0x00007ff524550bd0:   00007ff412051c40 00007ff412051c44
0x00007ff524550be0:   00007ff412051c38 00007ff412051c3c
0x00007ff524550bf0:   00007ff412051c30 00007ff412051c34
0x00007ff524550c00:   00007ff412051c28 00007ff412051c2c
0x00007ff524550c10:   00007ff412051c20 00007ff412051c24
0x00007ff524550c20:   00007ff412051c18 00007ff412051c1c
0x00007ff524550c30:   00007ff412051c10 00007ff412051c14
0x00007ff524550c40:   00007ff412051c08 00007ff412051c0c
0x00007ff524550c50:   00007ff412051c00 00007ff412051c04
0x00007ff524550c60:   00007ff5300fc930 00007ff53523da30
0x00007ff524550c70:   00007ff5180da030 00007ff53002d470
0x00007ff524550c80:   00007ff400000001 0000000680000000
0x00007ff524550c90:   000000075da20000 00007ff53002d470
0x00007ff524550ca0:   00007ff5300fc930 00007ff53523da30
0x00007ff524550cb0:   00007ff5180da030 00007ff53002d470
0x00007ff524550cc0:   00007ff400000001 0000000680000000
0x00007ff524550cd0:   000000075dc20000 00007ff53002d470 

Instructions: (pc=0x00007ff53497110c)
0x00007ff5349710ec:   48 8d 04 07 48 39 c1 73 d8 48 89 df e8 03 fa ff
0x00007ff5349710fc:   ff 48 89 d8 5b 41 5c c9 c3 0f 1f 00 48 8b 46 20
0x00007ff53497110c:   48 8b 78 08 48 8b 10 48 83 c0 10 48 89 03 48 89
0x00007ff53497111c:   43 28 48 89 53 20 48 89 7b 08 e8 c5 1c f0 ff 48 

Register to memory mapping:

RAX=0x0000000600000008 is an unknown value
RBX=0x00007ff524551120 is an unknown value
RCX=0x00007ff5e4493400 is an unknown value
RDX=0x00007ff524550b60 is an unknown value
RSP=0x00007ff524550ae0 is an unknown value
RBP=0x00007ff524550af0 is an unknown value
RSI=0x00007ff4e8014818 is an unknown value
RDI=0x00007ff52c7aa360 is pointing into interpreter code (not bytecode specific)
R8 =0x000000000000000b is an unknown value
R9 =0x0000000000000018 is an unknown value
R10=0x0000000000007fe8 is an unknown value
R11=0x00007ff4e80004d8 is an unknown value
R12=0x00007ff4e8014818 is an unknown value
R13=0x00007ff524550b60 is an unknown value
R14=0x00007ff524551120 is an unknown value
R15=0x00007ff53529f230: <offset 0xe50230> in /usr/java/jdk1.7.0_80/jre/lib/amd64/server/libjvm.so at 0x00007ff53444f000


Stack: [0x00007ff524452000,0x00007ff524553000],  sp=0x00007ff524550ae0,  free space=1018k
Native frames: (J=compiled Java code, j=interpreted, Vv=VM code, C=native code)
V  [libjvm.so+0x52210c]  frame::sender(RegisterMap*) const+0x7c
V  [libjvm.so+0x51eb78]  frame::real_sender(RegisterMap*) const+0x18
V  [libjvm.so+0x999223]  vframe::sender() const+0x63
V  [libjvm.so+0x9974aa]  vframe::java_sender() const+0x2a
V  [libjvm.so+0x307d4c]  get_or_compute_monitor_info(JavaThread*)+0x24c
V  [libjvm.so+0x3091dc]  bulk_revoke_or_rebias_at_safepoint(oopDesc*, bool, bool, JavaThread*)+0x45c
V  [libjvm.so+0x309975]  VM_BulkRevokeBias::doit()+0x35
V  [libjvm.so+0x9abf35]  VM_Operation::evaluate()+0x55
V  [libjvm.so+0x9aa2fa]  VMThread::evaluate_operation(VM_Operation*)+0xba
V  [libjvm.so+0x9aa67e]  VMThread::loop()+0x1ce
V  [libjvm.so+0x9aaaf0]  VMThread::run()+0x70
V  [libjvm.so+0x8238c8]  java_start(Thread*)+0x108

VM_Operation (0x00007ff41209e100): BulkRevokeBias, mode: safepoint, requested by thread 0x00007ff4f8001800


---------------  P R O C E S S  ---------------

Java Threads: ( => current thread )
  0x00007ff4ec01f000 JavaThread "CloudSolrClient ThreadPool-1-thread-458" [_thread_blocked, id=16656, stack(0x00007ff410850000,0x00007ff410951000)]
  0x00007ff4b4013000 JavaThread "Java2D Disposer" daemon [_thread_blocked, id=26336, stack(0x00007ff410d8e000,0x00007ff410e8f000)]
  0x00007ff52803a000 JavaThread "pool-3-thread-1" [_thread_blocked, id=25217, stack(0x00007ff410c8d000,0x00007ff410d8e000)]
  0x00007ff464003800 JavaThread "myScheduler-2" [_thread_blocked, id=26447, stack(0x00007ff410f90000,0x00007ff411091000)]
  0x00007ff4d4002000 JavaThread "Attach Listener" daemon [_thread_blocked, id=23685, stack(0x00007ff410e8f000,0x00007ff410f90000)]
  0x00007ff42c0b7000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-198-EventThread" daemon [_thread_blocked, id=22912, stack(0x00007ff411091000,0x00007ff411192000)]
  0x00007ff42c0b5800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-198-SendThread(10.4.68.20:2181)" daemon [_thread_in_native, id=22910, stack(0x00007ff411192000,0x00007ff411293000)]
  0x00007ff45c119000 JavaThread "New I/O server worker #1-1" daemon [_thread_in_native, id=18153, stack(0x00007ff411293000,0x00007ff411394000)]
  0x00007ff43c06e000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-200" daemon [_thread_blocked, id=18103, stack(0x00007ff411394000,0x00007ff411495000)]
  0x00007ff43011e000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-199" daemon [_thread_blocked, id=18101, stack(0x00007ff411495000,0x00007ff411596000)]
  0x00007ff43011b800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-198" daemon [_thread_blocked, id=18095, stack(0x00007ff411596000,0x00007ff411697000)]
  0x00007ff430119800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-197" daemon [_thread_blocked, id=18094, stack(0x00007ff411697000,0x00007ff411798000)]
  0x00007ff430117800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-196" daemon [_thread_blocked, id=18093, stack(0x00007ff411798000,0x00007ff411899000)]
  0x00007ff430115000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-195" daemon [_thread_blocked, id=18086, stack(0x00007ff411899000,0x00007ff41199a000)]
  0x00007ff430113000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-194" daemon [_thread_blocked, id=18072, stack(0x00007ff41199a000,0x00007ff411a9b000)]
  0x00007ff430111000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-193" daemon [_thread_blocked, id=18071, stack(0x00007ff411a9b000,0x00007ff411b9c000)]
  0x00007ff43010f000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-192" daemon [_thread_blocked, id=18070, stack(0x00007ff411b9c000,0x00007ff411c9d000)]
  0x00007ff43010c800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-191" daemon [_thread_blocked, id=18042, stack(0x00007ff411c9d000,0x00007ff411d9e000)]
  0x00007ff43010a800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-190" daemon [_thread_blocked, id=18029, stack(0x00007ff411d9e000,0x00007ff411e9f000)]
  0x00007ff430108800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-189" daemon [_thread_blocked, id=18025, stack(0x00007ff411e9f000,0x00007ff411fa0000)]
  0x00007ff4f8001800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-188" daemon [_thread_blocked, id=18020, stack(0x00007ff411fa0000,0x00007ff4120a1000)]
  0x00007ff430106800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-187" daemon [_thread_blocked, id=18018, stack(0x00007ff4120a1000,0x00007ff4121a2000)]
  0x00007ff430105000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-186" daemon [_thread_blocked, id=18010, stack(0x00007ff4121a2000,0x00007ff4122a3000)]
  0x00007ff430103000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-185" daemon [_thread_blocked, id=18002, stack(0x00007ff4122a3000,0x00007ff4123a4000)]
  0x00007ff45c0fe000 JavaThread "New I/O server worker #1-9" daemon [_thread_in_native, id=17990, stack(0x00007ff4123a4000,0x00007ff4124a5000)]
  0x00007ff45c0e3000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-184" daemon [_thread_blocked, id=17989, stack(0x00007ff4124a5000,0x00007ff4125a6000)]
  0x00007ff430100800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-183" daemon [_thread_blocked, id=17986, stack(0x00007ff4125a6000,0x00007ff4126a7000)]
  0x00007ff43c06c000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-182" daemon [_thread_blocked, id=17966, stack(0x00007ff4126a7000,0x00007ff4127a8000)]
  0x00007ff43c06a800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-181" daemon [_thread_in_native, id=17965, stack(0x00007ff4127a8000,0x00007ff4128a9000)]
  0x00007ff43c069000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-180" daemon [_thread_blocked, id=17964, stack(0x00007ff4128a9000,0x00007ff4129aa000)]
  0x00007ff43c066800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-179" daemon [_thread_blocked, id=17963, stack(0x00007ff4129aa000,0x00007ff412aab000)]
  0x00007ff43c064800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-178" daemon [_thread_blocked, id=17961, stack(0x00007ff412aab000,0x00007ff412bac000)]
  0x00007ff43c062800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-177" daemon [_thread_blocked, id=17960, stack(0x00007ff412bac000,0x00007ff412cad000)]
  0x00007ff4300fe800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-176" daemon [_thread_blocked, id=17958, stack(0x00007ff412cad000,0x00007ff412dae000)]
  0x00007ff4300fc800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-175" daemon [_thread_blocked, id=17952, stack(0x00007ff412dae000,0x00007ff412eaf000)]
  0x00007ff4300fa800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-174" daemon [_thread_blocked, id=17951, stack(0x00007ff412eaf000,0x00007ff412fb0000)]
  0x00007ff4300f8000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-173" daemon [_thread_blocked, id=17950, stack(0x00007ff412fb0000,0x00007ff4130b1000)]
  0x00007ff4300f6000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-172" daemon [_thread_blocked, id=17944, stack(0x00007ff4130b1000,0x00007ff4131b2000)]
  0x00007ff4300f4000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-171" daemon [_thread_blocked, id=17934, stack(0x00007ff4131b2000,0x00007ff4132b3000)]
  0x00007ff4300f1800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-170" daemon [_thread_blocked, id=17921, stack(0x00007ff4132b3000,0x00007ff4133b4000)]
  0x00007ff4300ef800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-169" daemon [_thread_blocked, id=17920, stack(0x00007ff4133b4000,0x00007ff4134b5000)]
  0x00007ff4300ed800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-168" daemon [_thread_blocked, id=17914, stack(0x00007ff4134b5000,0x00007ff4135b6000)]
  0x00007ff4300eb800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-167" daemon [_thread_blocked, id=17834, stack(0x00007ff4135b6000,0x00007ff4136b7000)]
  0x00007ff4300e9000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-166" daemon [_thread_blocked, id=17833, stack(0x00007ff4136b7000,0x00007ff4137b8000)]
  0x00007ff4300e7000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-165" daemon [_thread_blocked, id=17821, stack(0x00007ff4137b8000,0x00007ff4138b9000)]
  0x00007ff4300e5000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-164" daemon [_thread_blocked, id=17816, stack(0x00007ff4138b9000,0x00007ff4139ba000)]
  0x00007ff4300e3800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-163" daemon [_thread_blocked, id=17806, stack(0x00007ff4139ba000,0x00007ff413abb000)]
  0x00007ff4300e2000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-162" daemon [_thread_blocked, id=17803, stack(0x00007ff413abb000,0x00007ff413bbc000)]
  0x00007ff43c060800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-161" daemon [_thread_blocked, id=17781, stack(0x00007ff413bbc000,0x00007ff413cbd000)]
  0x00007ff43c05e800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-160" daemon [_thread_blocked, id=17780, stack(0x00007ff413cbd000,0x00007ff413dbe000)]
  0x00007ff43c05c800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-159" daemon [_thread_blocked, id=17779, stack(0x00007ff413dbe000,0x00007ff413ebf000)]
  0x00007ff43c05a800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-158" daemon [_thread_blocked, id=17778, stack(0x00007ff413ebf000,0x00007ff413fc0000)]
  0x00007ff43c058800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-157" daemon [_thread_blocked, id=17777, stack(0x00007ff413fc0000,0x00007ff4140c1000)]
  0x00007ff43c056800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-156" daemon [_thread_blocked, id=17775, stack(0x00007ff4140c1000,0x00007ff4141c2000)]
  0x00007ff43c054800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-155" daemon [_thread_blocked, id=17766, stack(0x00007ff4141c2000,0x00007ff4142c3000)]
  0x00007ff4300df800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-154" daemon [_thread_blocked, id=17764, stack(0x00007ff4142c3000,0x00007ff4143c4000)]
  0x00007ff4300dd800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-153" daemon [_thread_blocked, id=17758, stack(0x00007ff4143c4000,0x00007ff4144c5000)]
  0x00007ff4300db800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-152" daemon [_thread_blocked, id=17757, stack(0x00007ff4144c5000,0x00007ff4145c6000)]
  0x00007ff4300d9000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-151" daemon [_thread_blocked, id=17755, stack(0x00007ff4145c6000,0x00007ff4146c7000)]
  0x00007ff4300d7000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-150" daemon [_thread_blocked, id=17746, stack(0x00007ff4146c7000,0x00007ff4147c8000)]
  0x00007ff4300d5000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-149" daemon [_thread_blocked, id=17739, stack(0x00007ff4147c8000,0x00007ff4148c9000)]
  0x00007ff4300d3000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-148" daemon [_thread_blocked, id=17733, stack(0x00007ff4148c9000,0x00007ff4149ca000)]
  0x00007ff4300d1800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-147" daemon [_thread_blocked, id=17732, stack(0x00007ff4149ca000,0x00007ff414acb000)]
  0x00007ff4300cf800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-146" daemon [_thread_blocked, id=17717, stack(0x00007ff414acb000,0x00007ff414bcc000)]
  0x00007ff4300ce000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-145" daemon [_thread_blocked, id=17688, stack(0x00007ff414bcc000,0x00007ff414ccd000)]
  0x00007ff4300cc000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-144" daemon [_thread_blocked, id=17685, stack(0x00007ff414ccd000,0x00007ff414dce000)]
  0x00007ff4300ca000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-143" daemon [_thread_blocked, id=17680, stack(0x00007ff414dce000,0x00007ff414ecf000)]
  0x00007ff4300c8800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-142" daemon [_thread_blocked, id=17673, stack(0x00007ff414ecf000,0x00007ff414fd0000)]
  0x00007ff4300c6800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-141" daemon [_thread_blocked, id=17667, stack(0x00007ff414fd0000,0x00007ff4150d1000)]
  0x0000000001272000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-140" daemon [_thread_blocked, id=17661, stack(0x00007ff4150d1000,0x00007ff4151d2000)]
  0x00007ff4300c4800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-139" daemon [_thread_blocked, id=17658, stack(0x00007ff4151d2000,0x00007ff4152d3000)]
  0x00007ff43c052000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-138" daemon [_thread_blocked, id=17622, stack(0x00007ff4152d3000,0x00007ff4153d4000)]
  0x00007ff43c050000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-137" daemon [_thread_blocked, id=17621, stack(0x00007ff4153d4000,0x00007ff4154d5000)]
  0x00007ff43c04e800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-136" daemon [_thread_blocked, id=17620, stack(0x00007ff4154d5000,0x00007ff4155d6000)]
  0x00007ff43c04c800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-135" daemon [_thread_blocked, id=17619, stack(0x00007ff4155d6000,0x00007ff4156d7000)]
  0x00007ff43c04a800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-134" daemon [_thread_blocked, id=17618, stack(0x00007ff4156d7000,0x00007ff4157d8000)]
  0x00007ff43c048800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-133" daemon [_thread_blocked, id=17617, stack(0x00007ff4157d8000,0x00007ff4158d9000)]
  0x00007ff4300c2000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-132" daemon [_thread_blocked, id=17615, stack(0x00007ff4158d9000,0x00007ff4159da000)]
  0x00007ff45c0e0800 JavaThread "New I/O server worker #1-8" daemon [_thread_blocked, id=17614, stack(0x00007ff4159da000,0x00007ff415adb000)]
  0x00007ff45c0ac000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-131" daemon [_thread_blocked, id=17613, stack(0x00007ff415adb000,0x00007ff415bdc000)]
  0x00007ff4300c0000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-130" daemon [_thread_blocked, id=17610, stack(0x00007ff415bdc000,0x00007ff415cdd000)]
  0x00007ff4300be000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-129" daemon [_thread_blocked, id=17609, stack(0x00007ff415cdd000,0x00007ff415dde000)]
  0x00007ff4300bc000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-128" daemon [_thread_blocked, id=17606, stack(0x00007ff415dde000,0x00007ff415edf000)]
  0x00007ff4300b9800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-127" daemon [_thread_blocked, id=17597, stack(0x00007ff415edf000,0x00007ff415fe0000)]
  0x00007ff4300b7800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-126" daemon [_thread_blocked, id=17591, stack(0x00007ff415fe0000,0x00007ff4160e1000)]
  0x00007ff4300b5800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-125" daemon [_thread_blocked, id=17584, stack(0x00007ff4160e1000,0x00007ff4161e2000)]
  0x00007ff4300b3000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-124" daemon [_thread_blocked, id=17583, stack(0x00007ff4161e2000,0x00007ff4162e3000)]
  0x00007ff4300b1000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-123" daemon [_thread_blocked, id=17575, stack(0x00007ff4162e3000,0x00007ff4163e4000)]
  0x00007ff4300af000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-122" daemon [_thread_blocked, id=17550, stack(0x00007ff4163e4000,0x00007ff4164e5000)]
  0x00007ff4300ad000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-121" daemon [_thread_blocked, id=17542, stack(0x00007ff4164e5000,0x00007ff4165e6000)]
  0x00007ff4300ab000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-120" daemon [_thread_blocked, id=17538, stack(0x00007ff4165e6000,0x00007ff4166e7000)]
  0x00007ff4300a9000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-119" daemon [_thread_blocked, id=17533, stack(0x00007ff4166e7000,0x00007ff4167e8000)]
  0x00007ff4300a7800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-118" daemon [_thread_blocked, id=17530, stack(0x00007ff4167e8000,0x00007ff4168e9000)]
  0x00007ff4300a5800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-117" daemon [_thread_blocked, id=17525, stack(0x00007ff4168e9000,0x00007ff4169ea000)]
  0x00007ff43c046800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-116" daemon [_thread_blocked, id=17520, stack(0x00007ff4169ea000,0x00007ff416aeb000)]
  0x00007ff43c044000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-115" daemon [_thread_blocked, id=17519, stack(0x00007ff416aeb000,0x00007ff416bec000)]
  0x00007ff43c042000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-114" daemon [_thread_blocked, id=17518, stack(0x00007ff416bec000,0x00007ff416ced000)]
  0x00007ff43c040000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-113" daemon [_thread_blocked, id=17517, stack(0x00007ff416ced000,0x00007ff416dee000)]
  0x00007ff43c03d800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-112" daemon [_thread_blocked, id=17515, stack(0x00007ff416dee000,0x00007ff416eef000)]
  0x00007ff43c03b800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-111" daemon [_thread_blocked, id=17501, stack(0x00007ff416eef000,0x00007ff416ff0000)]
  0x00007ff43c039800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-110" daemon [_thread_blocked, id=17499, stack(0x00007ff416ff0000,0x00007ff4170f1000)]
  0x00007ff4300a3800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-109" daemon [_thread_blocked, id=17496, stack(0x00007ff4170f1000,0x00007ff4171f2000)]
  0x00007ff4300a1000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-108" daemon [_thread_blocked, id=17490, stack(0x00007ff4171f2000,0x00007ff4172f3000)]
  0x00007ff43009f000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-107" daemon [_thread_blocked, id=17488, stack(0x00007ff4172f3000,0x00007ff4173f4000)]
  0x00007ff43009d000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-106" daemon [_thread_blocked, id=17486, stack(0x00007ff4173f4000,0x00007ff4174f5000)]
  0x00007ff43009b800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-105" daemon [_thread_blocked, id=17480, stack(0x00007ff4174f5000,0x00007ff4175f6000)]
  0x00007ff43009a000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-104" daemon [_thread_blocked, id=17471, stack(0x00007ff4175f6000,0x00007ff4176f7000)]
  0x00007ff430097800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-103" daemon [_thread_blocked, id=17466, stack(0x00007ff4176f7000,0x00007ff4177f8000)]
  0x00007ff430095800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-102" daemon [_thread_blocked, id=17462, stack(0x00007ff4177f8000,0x00007ff4178f9000)]
  0x00007ff430093800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-101" daemon [_thread_blocked, id=17452, stack(0x00007ff4178f9000,0x00007ff4179fa000)]
  0x00007ff490001800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-100" daemon [_thread_blocked, id=17442, stack(0x00007ff4179fa000,0x00007ff417afb000)]
  0x00007ff430091000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-99" daemon [_thread_blocked, id=17439, stack(0x00007ff417afb000,0x00007ff417bfc000)]
  0x00007ff43008f800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-98" daemon [_thread_blocked, id=17408, stack(0x00007ff417bfc000,0x00007ff417cfd000)]
  0x00007ff45c0aa000 JavaThread "New I/O server worker #1-7" daemon [_thread_in_native, id=17404, stack(0x00007ff417cfd000,0x00007ff417dfe000)]
  0x00007ff45c0a8800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-97" daemon [_thread_blocked, id=17403, stack(0x00007ff417dfe000,0x00007ff417eff000)]
  0x00007ff43008d000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-96" daemon [_thread_blocked, id=17394, stack(0x00007ff417eff000,0x00007ff418000000)]
  0x00007ff43008b800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-95" daemon [_thread_blocked, id=17388, stack(0x00007ff41c0c1000,0x00007ff41c1c2000)]
  0x00007ff430089800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-94" daemon [_thread_blocked, id=17383, stack(0x00007ff41c1c2000,0x00007ff41c2c3000)]
  0x00007ff430088000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-93" daemon [_thread_blocked, id=17377, stack(0x00007ff41c2c3000,0x00007ff41c3c4000)]
  0x00007ff43c037800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-92" daemon [_thread_blocked, id=17371, stack(0x00007ff41c3c4000,0x00007ff41c4c5000)]
  0x00007ff43c035000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-91" daemon [_thread_blocked, id=17370, stack(0x00007ff41c4c5000,0x00007ff41c5c6000)]
  0x00007ff43c033000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-90" daemon [_thread_blocked, id=17369, stack(0x00007ff41c5c6000,0x00007ff41c6c7000)]
  0x00007ff43c031000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-89" daemon [_thread_blocked, id=17368, stack(0x00007ff41c6c7000,0x00007ff41c7c8000)]
  0x00007ff43c02e800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-88" daemon [_thread_blocked, id=17367, stack(0x00007ff41c7c8000,0x00007ff41c8c9000)]
  0x00007ff43c02c800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-87" daemon [_thread_blocked, id=17366, stack(0x00007ff41c8c9000,0x00007ff41c9ca000)]
  0x00007ff430086000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-86" daemon [_thread_blocked, id=17364, stack(0x00007ff41c9ca000,0x00007ff41cacb000)]
  0x00007ff430084800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-85" daemon [_thread_blocked, id=17330, stack(0x00007ff41cacb000,0x00007ff41cbcc000)]
  0x00007ff430083000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-84" daemon [_thread_blocked, id=17329, stack(0x00007ff41cbcc000,0x00007ff41cccd000)]
  0x00007ff430080800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-83" daemon [_thread_blocked, id=17320, stack(0x00007ff41cccd000,0x00007ff41cdce000)]
  0x00007ff43007e800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-82" daemon [_thread_blocked, id=17312, stack(0x00007ff41cdce000,0x00007ff41cecf000)]
  0x00007ff43007c800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-81" daemon [_thread_blocked, id=17304, stack(0x00007ff41cecf000,0x00007ff41cfd0000)]
  0x00007ff43007a800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-80" daemon [_thread_blocked, id=17294, stack(0x00007ff41cfd0000,0x00007ff41d0d1000)]
  0x00007ff430079000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-79" daemon [_thread_blocked, id=17293, stack(0x00007ff41d0d1000,0x00007ff41d1d2000)]
  0x00007ff430077000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-78" daemon [_thread_blocked, id=17283, stack(0x00007ff41d1d2000,0x00007ff41d2d3000)]
  0x00007ff430075000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-77" daemon [_thread_blocked, id=17274, stack(0x00007ff41d2d3000,0x00007ff41d3d4000)]
  0x00007ff430073000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-76" daemon [_thread_blocked, id=17249, stack(0x00007ff41d3d4000,0x00007ff41d4d5000)]
  0x00007ff430070800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-75" daemon [_thread_blocked, id=17244, stack(0x00007ff41d4d5000,0x00007ff41d5d6000)]
  0x00007ff43006e800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-74" daemon [_thread_blocked, id=17238, stack(0x00007ff41d5d6000,0x00007ff41d6d7000)]
  0x00007ff43006c000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-73" daemon [_thread_blocked, id=17227, stack(0x00007ff41d6d7000,0x00007ff41d7d8000)]
  0x00007ff43005c800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-72" daemon [_thread_blocked, id=17224, stack(0x00007ff41d7d8000,0x00007ff41d8d9000)]
  0x00007ff43c02a000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-71" daemon [_thread_blocked, id=17219, stack(0x00007ff41d8d9000,0x00007ff41d9da000)]
  0x00007ff43c028000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-70" daemon [_thread_blocked, id=17218, stack(0x00007ff41d9da000,0x00007ff41dadb000)]
  0x00007ff43c026000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-69" daemon [_thread_blocked, id=17217, stack(0x00007ff41dadb000,0x00007ff41dbdc000)]
  0x00007ff43c023800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-68" daemon [_thread_blocked, id=17216, stack(0x00007ff41dbdc000,0x00007ff41dcdd000)]
  0x00007ff43c021800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-67" daemon [_thread_blocked, id=17215, stack(0x00007ff41dcdd000,0x00007ff41ddde000)]
  0x00007ff43c01f800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-66" daemon [_thread_blocked, id=17214, stack(0x00007ff41ddde000,0x00007ff41dedf000)]
  0x00007ff43c01d800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-65" daemon [_thread_blocked, id=17212, stack(0x00007ff41dedf000,0x00007ff41dfe0000)]
  0x00007ff43005b000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-64" daemon [_thread_blocked, id=17210, stack(0x00007ff41dfe0000,0x00007ff41e0e1000)]
  0x00007ff430059800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-63" daemon [_thread_blocked, id=17187, stack(0x00007ff41e0e1000,0x00007ff41e1e2000)]
  0x00007ff430057800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-62" daemon [_thread_blocked, id=17186, stack(0x00007ff41e1e2000,0x00007ff41e2e3000)]
  0x00007ff430056000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-61" daemon [_thread_blocked, id=17185, stack(0x00007ff41e2e3000,0x00007ff41e3e4000)]
  0x00007ff430054000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-60" daemon [_thread_blocked, id=17178, stack(0x00007ff41e3e4000,0x00007ff41e4e5000)]
  0x00007ff430052000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-59" daemon [_thread_blocked, id=17173, stack(0x00007ff41e4e5000,0x00007ff41e5e6000)]
  0x00007ff43c01b800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-58" daemon [_thread_blocked, id=17152, stack(0x00007ff41e5e6000,0x00007ff41e6e7000)]
  0x00007ff430050800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-57" daemon [_thread_blocked, id=17151, stack(0x00007ff41e6e7000,0x00007ff41e7e8000)]
  0x00007ff43004e800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-56" daemon [_thread_blocked, id=17144, stack(0x00007ff41e7e8000,0x00007ff41e8e9000)]
  0x00007ff43004d000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-55" daemon [_thread_blocked, id=17135, stack(0x00007ff41e8e9000,0x00007ff41e9ea000)]
  0x00007ff45c0a5000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-54" daemon [_thread_blocked, id=17119, stack(0x00007ff41e9ea000,0x00007ff41eaeb000)]
  0x00007ff43004b000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-53" daemon [_thread_blocked, id=17108, stack(0x00007ff41eaeb000,0x00007ff41ebec000)]
  0x00007ff430049000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-52" daemon [_thread_blocked, id=17097, stack(0x00007ff41ebec000,0x00007ff41eced000)]
  0x00007ff430047800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-51" daemon [_thread_blocked, id=17070, stack(0x00007ff41eced000,0x00007ff41edee000)]
  0x00007ff430045800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-50" daemon [_thread_blocked, id=17058, stack(0x00007ff41edee000,0x00007ff41eeef000)]
  0x00007ff430043800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-49" daemon [_thread_blocked, id=16829, stack(0x00007ff41eeef000,0x00007ff41eff0000)]
  0x00007ff430041800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-48" daemon [_thread_blocked, id=16804, stack(0x00007ff41eff0000,0x00007ff41f0f1000)]
  0x00007ff46000e800 JavaThread "DubboResponseTimeoutScanTimer" daemon [_thread_blocked, id=16770, stack(0x00007ff41f0f1000,0x00007ff41f1f2000)]
  0x00007ff43003f800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-47" daemon [_thread_blocked, id=16769, stack(0x00007ff41f1f2000,0x00007ff41f2f3000)]
  0x00007ff43c018000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-46" daemon [_thread_blocked, id=16765, stack(0x00007ff41f2f3000,0x00007ff41f3f4000)]
  0x00007ff43003d000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-45" daemon [_thread_blocked, id=16728, stack(0x00007ff41f3f4000,0x00007ff41f4f5000)]
  0x00007ff43003b000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-44" daemon [_thread_blocked, id=16727, stack(0x00007ff41f4f5000,0x00007ff41f5f6000)]
  0x00007ff430039000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-43" daemon [_thread_blocked, id=16720, stack(0x00007ff41f5f6000,0x00007ff41f6f7000)]
  0x00007ff430036800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-42" daemon [_thread_blocked, id=16714, stack(0x00007ff41f6f7000,0x00007ff41f7f8000)]
  0x00007ff430035000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-41" daemon [_thread_blocked, id=16689, stack(0x00007ff41f7f8000,0x00007ff41f8f9000)]
  0x00007ff430033000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-40" daemon [_thread_blocked, id=16682, stack(0x00007ff41f8f9000,0x00007ff41f9fa000)]
  0x00007ff430031800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-39" daemon [_thread_blocked, id=16681, stack(0x00007ff41f9fa000,0x00007ff41fafb000)]
  0x00007ff430030000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-38" daemon [_thread_blocked, id=16668, stack(0x00007ff41fafb000,0x00007ff41fbfc000)]
  0x00007ff43002d800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-37" daemon [_thread_blocked, id=16660, stack(0x00007ff41fbfc000,0x00007ff41fcfd000)]
  0x00007ff43002b800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-36" daemon [_thread_blocked, id=16652, stack(0x00007ff41fcfd000,0x00007ff41fdfe000)]
  0x00007ff430029800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-35" daemon [_thread_blocked, id=16634, stack(0x00007ff41fdfe000,0x00007ff41feff000)]
  0x00007ff430028000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-34" daemon [_thread_blocked, id=16628, stack(0x00007ff41feff000,0x00007ff420000000)]
  0x00007ff430026800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-33" daemon [_thread_blocked, id=16621, stack(0x00007ff4d804d000,0x00007ff4d814e000)]
  0x00007ff430024000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-32" daemon [_thread_blocked, id=16615, stack(0x00007ff4d814e000,0x00007ff4d824f000)]
  0x00007ff43c016000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-31" daemon [_thread_blocked, id=16610, stack(0x00007ff4d824f000,0x00007ff4d8350000)]
  0x00007ff43c014000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-30" daemon [_thread_blocked, id=16609, stack(0x00007ff4d8350000,0x00007ff4d8451000)]
  0x00007ff43c012800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-29" daemon [_thread_blocked, id=16608, stack(0x00007ff4d8451000,0x00007ff4d8552000)]
  0x00007ff43c010800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-28" daemon [_thread_blocked, id=16607, stack(0x00007ff4d8552000,0x00007ff4d8653000)]
  0x00007ff43c00f000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-27" daemon [_thread_blocked, id=16606, stack(0x00007ff4d8653000,0x00007ff4d8754000)]
  0x00007ff43c00b000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-26" daemon [_thread_blocked, id=16605, stack(0x00007ff4d8754000,0x00007ff4d8855000)]
  0x00007ff43c00c000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-25" daemon [_thread_blocked, id=16604, stack(0x00007ff4d8855000,0x00007ff4d8956000)]
  0x00007ff43c008000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-24" daemon [_thread_blocked, id=16603, stack(0x00007ff4d8956000,0x00007ff4d8a57000)]
  0x00007ff43c006000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-23" daemon [_thread_blocked, id=16601, stack(0x00007ff4d8a57000,0x00007ff4d8b58000)]
  0x00007ff43c004000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-22" daemon [_thread_blocked, id=16600, stack(0x00007ff4d8b58000,0x00007ff4d8c59000)]
  0x00007ff43c002000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-21" daemon [_thread_blocked, id=16599, stack(0x00007ff4d8c59000,0x00007ff4d8d5a000)]
  0x00007ff430022000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-20" daemon [_thread_blocked, id=16598, stack(0x00007ff4d8d5a000,0x00007ff4d8e5b000)]
  0x00007ff430020000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-19" daemon [_thread_blocked, id=16593, stack(0x00007ff4d8e5b000,0x00007ff4d8f5c000)]
  0x00007ff43001e000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-18" daemon [_thread_blocked, id=16592, stack(0x00007ff4d8f5c000,0x00007ff4d905d000)]
  0x00007ff43001c800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-17" daemon [_thread_blocked, id=16591, stack(0x00007ff4d905d000,0x00007ff4d915e000)]
  0x00007ff43001a800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-16" daemon [_thread_blocked, id=16568, stack(0x00007ff4d915e000,0x00007ff4d925f000)]
  0x00007ff430019000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-15" daemon [_thread_blocked, id=16558, stack(0x00007ff4d925f000,0x00007ff4d9360000)]
  0x00007ff430017800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-14" daemon [_thread_blocked, id=16550, stack(0x00007ff4d9360000,0x00007ff4d9461000)]
  0x00007ff43006a000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-13" daemon [_thread_blocked, id=16549, stack(0x00007ff4d9461000,0x00007ff4d9562000)]
  0x00007ff430068000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-12" daemon [_thread_blocked, id=16544, stack(0x00007ff4d9562000,0x00007ff4d9663000)]
  0x00007ff430066800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-11" daemon [_thread_blocked, id=16534, stack(0x00007ff4d9663000,0x00007ff4d9764000)]
  0x00007ff430065000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-10" daemon [_thread_blocked, id=16529, stack(0x00007ff4d9764000,0x00007ff4d9865000)]
  0x00007ff430063800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-9" daemon [_thread_blocked, id=16507, stack(0x00007ff4d9865000,0x00007ff4d9966000)]
  0x00007ff430062800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-8" daemon [_thread_blocked, id=16501, stack(0x00007ff4d9966000,0x00007ff4d9a67000)]
  0x00007ff430060800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-7" daemon [_thread_blocked, id=16496, stack(0x00007ff4d9a67000,0x00007ff4d9b68000)]
  0x00007ff430013800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-6" daemon [_thread_blocked, id=16492, stack(0x00007ff4d9b68000,0x00007ff4d9c69000)]
  0x00007ff45c099800 JavaThread "New I/O server worker #1-5" daemon [_thread_blocked, id=16490, stack(0x00007ff4d9c69000,0x00007ff4d9d6a000)]
  0x00007ff45c07e800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-5" daemon [_thread_blocked, id=16489, stack(0x00007ff4d9d6a000,0x00007ff4d9e6b000)]
  0x00007ff4cc19f800 JavaThread "TingYun Harvest Service 1" daemon [_thread_blocked, id=16488, stack(0x00007ff4d9e6b000,0x00007ff4d9f6c000)]
  0x00007ff45c07c800 JavaThread "New I/O server worker #1-4" daemon [_thread_in_native, id=16485, stack(0x00007ff4d9f6c000,0x00007ff4da06d000)]
  0x00007ff45c062000 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-4" daemon [_thread_blocked, id=16484, stack(0x00007ff4da06d000,0x00007ff4da16e000)]
  0x00007ff45c060800 JavaThread "New I/O server worker #1-3" daemon [_thread_in_native, id=16482, stack(0x00007ff4fc023000,0x00007ff4fc124000)]
  0x00007ff45c045800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-3" daemon [_thread_blocked, id=16481, stack(0x00007ff4fc124000,0x00007ff4fc225000)]
  0x00007ff45c045000 JavaThread "New I/O server worker #1-2" daemon [_thread_blocked, id=16479, stack(0x00007ff4fc225000,0x00007ff4fc326000)]
  0x00007ff45c005800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-2" daemon [_thread_blocked, id=16477, stack(0x00007ff4fc326000,0x00007ff4fc427000)]
  0x00007ff45c00f800 JavaThread "New I/O server worker #1-6" daemon [_thread_in_native, id=16474, stack(0x00007ff4fc427000,0x00007ff4fc528000)]
  0x00007ff45c002800 JavaThread "DubboServerHandler-10.4.68.18:20882-thread-1" daemon [_thread_blocked, id=16472, stack(0x00007ff4fc528000,0x00007ff4fc629000)]
  0x00007ff531e79800 JavaThread "DubboSaveRegistryCache-thread-1" daemon [_thread_blocked, id=16468, stack(0x00007ff4fc629000,0x00007ff4fc72a000)]
  0x00007ff531e88800 JavaThread "main-EventThread" daemon [_thread_blocked, id=16467, stack(0x00007ff4fc72a000,0x00007ff4fc82b000)]
  0x00007ff531e7d800 JavaThread "main-SendThread(10.4.68.22:2181)" daemon [_thread_in_native, id=16466, stack(0x00007ff4fc82b000,0x00007ff4fc92c000)]
  0x00007ff531e62800 JavaThread "ZkClient-EventThread-59-10.4.68.20:2181,10.4.68.21:2181,10.4.68.22:2181" daemon [_thread_blocked, id=16465, stack(0x00007ff4fc92c000,0x00007ff4fca2d000)]
  0x00007ff531e51800 JavaThread "DubboRegistryFailedRetryTimer-thread-1" daemon [_thread_blocked, id=16464, stack(0x00007ff4fca2d000,0x00007ff4fcb2e000)]
  0x00007ff531e2d000 JavaThread "dubbo-remoting-server-heartbeat-thread-1" daemon [_thread_blocked, id=16463, stack(0x00007ff4fcb2e000,0x00007ff4fcc2f000)]
  0x00007ff531e2e000 JavaThread "New I/O server boss #1 ([id: 0x3f73a3dd, /0:0:0:0:0:0:0:0:20882])" daemon [_thread_in_native, id=16462, stack(0x00007ff4fcc2f000,0x00007ff4fcd30000)]
  0x00007ff531d6b000 JavaThread "pool-4-thread-1" [_thread_blocked, id=16460, stack(0x00007ff4fcd30000,0x00007ff4fce31000)]
  0x00007ff531bf0800 JavaThread "myScheduler-1" [_thread_blocked, id=16425, stack(0x00007ff4fce31000,0x00007ff4fcf32000)]
  0x00007ff48800d800 JavaThread "NettyClientWorkerThread_2" [_thread_blocked, id=16407, stack(0x00007ff4fcf32000,0x00007ff4fd033000)]
  0x00007ff531bbd000 JavaThread "MongoCleaner1826787415" daemon [_thread_blocked, id=16405, stack(0x00007ff4fd033000,0x00007ff4fd134000)]
  0x00007ff531bad800 JavaThread "cluster-1-thread-1" daemon [_thread_blocked, id=16404, stack(0x00007ff4fd134000,0x00007ff4fd235000)]
  0x00007ff531b80800 JavaThread "RebalanceService" [_thread_blocked, id=16403, stack(0x00007ff4fd235000,0x00007ff4fd336000)]
  0x00007ff531b7f000 JavaThread "PullMessageService" [_thread_blocked, id=16402, stack(0x00007ff4fd336000,0x00007ff4fd437000)]
  0x00007ff488009000 JavaThread "NettyClientWorkerThread_1" [_thread_blocked, id=16400, stack(0x00007ff4fd910000,0x00007ff4fda11000)]
  0x00007ff531b6d800 JavaThread "NettyClientSelector_1" [_thread_in_native, id=16399, stack(0x00007ff4fda11000,0x00007ff4fdb12000)]
  0x00007ff531b26000 JavaThread "MQClientFactoryScheduledThread" [_thread_blocked, id=16397, stack(0x00007ff4fdb12000,0x00007ff4fdc13000)]
  0x00007ff531a99000 JavaThread "ClientHouseKeepingService" daemon [_thread_blocked, id=16393, stack(0x00007ff4fdc13000,0x00007ff4fdd14000)]
  0x00007ff530d0b800 JavaThread "org.hibernate.cache.internal.StandardQueryCache.data" daemon [_thread_blocked, id=16386, stack(0x00007ff4fdf1a000,0x00007ff4fe01b000)]
  0x00007ff530e3f800 JavaThread "org.hibernate.cache.spi.UpdateTimestampsCache.data" daemon [_thread_blocked, id=16385, stack(0x00007ff4fe01b000,0x00007ff4fe11c000)]
  0x00007ff530d0e800 JavaThread "net.sf.ehcache.CacheManager@64068719" daemon [_thread_blocked, id=16384, stack(0x00007ff4fe11c000,0x00007ff4fe21d000)]
  0x00007ff5313d8800 JavaThread "Druid-ConnectionPool-Destroy-1218770462" daemon [_thread_blocked, id=16366, stack(0x00007ff4fe21d000,0x00007ff4fe31e000)]
  0x00007ff5313fa800 JavaThread "Druid-ConnectionPool-Create-1218770462" daemon [_thread_blocked, id=16364, stack(0x00007ff4fe31e000,0x00007ff4fe41f000)]
  0x00007ff531320800 JavaThread "Druid-ConnectionPool-Log-1218770462" daemon [_thread_blocked, id=16363, stack(0x00007ff4fe41f000,0x00007ff4fe520000)]
  0x00007ff5312a6000 JavaThread "Abandoned connection cleanup thread" daemon [_thread_blocked, id=16360, stack(0x00007ff4fe520000,0x00007ff4fe621000)]
  0x00007ff530b1c800 JavaThread "Service Thread" daemon [_thread_blocked, id=16346, stack(0x00007ff4fe722000,0x00007ff4fe823000)]
  0x00007ff530b1c000 JavaThread "C2 CompilerThread1" daemon [_thread_blocked, id=16345, stack(0x00007ff4fee6e000,0x00007ff4fef6f000)]
  0x00007ff530b1f000 JavaThread "C2 CompilerThread0" daemon [_thread_blocked, id=16344, stack(0x00007ff4fef6f000,0x00007ff4ff070000)]
  0x00007ff530b20000 JavaThread "TingYun Connection Service 1" daemon [_thread_blocked, id=16343, stack(0x00007ff4ff171000,0x00007ff4ff272000)]
  0x00007ff530b1b000 JavaThread "TingYun Deadlock Detector 1" daemon [_thread_blocked, id=16342, stack(0x00007ff4fec6c000,0x00007ff4fed6d000)]
  0x00007ff530b10800 JavaThread "TingYun Sampler Service 1" daemon [_thread_blocked, id=16341, stack(0x00007ff4fea6a000,0x00007ff4feb6b000)]
  0x00007ff530ac7000 JavaThread "ActionServiceProcessor 1" daemon [_thread_blocked, id=16340, stack(0x00007ff4feb6b000,0x00007ff4fec6c000)]
  0x00007ff530aba000 JavaThread "Tingyun Utilization Service 1" daemon [_thread_blocked, id=16339, stack(0x00007ff4ff070000,0x00007ff4ff171000)]
  0x00007ff530ad3800 JavaThread "TingYun Retransformer 1" daemon [_thread_blocked, id=16338, stack(0x00007ff4fed6d000,0x00007ff4fee6e000)]
  0x00007ff530196800 JavaThread "Signal Dispatcher" daemon [_thread_blocked, id=16278, stack(0x00007ff52404e000,0x00007ff52414f000)]
  0x00007ff530194800 JavaThread "Surrogate Locker Thread (Concurrent GC)" daemon [_thread_blocked, id=16277, stack(0x00007ff52414f000,0x00007ff524250000)]
  0x00007ff530173800 JavaThread "Finalizer" daemon [_thread_blocked, id=16276, stack(0x00007ff524250000,0x00007ff524351000)]
  0x00007ff530171800 JavaThread "Reference Handler" daemon [_thread_blocked, id=16275, stack(0x00007ff524351000,0x00007ff524452000)]
  0x00007ff53000a000 JavaThread "main" [_thread_blocked, id=16262, stack(0x00007ff53434e000,0x00007ff53444f000)]

Other Threads:
=>0x00007ff53016d000 VMThread [stack: 0x00007ff524452000,0x00007ff524553000] [id=16274]
  0x00007ff530b23000 WatcherThread [stack: 0x00007ff4fe621000,0x00007ff4fe722000] [id=16347]

VM state:at safepoint (normal execution)

VM Mutex/Monitor currently owned by a thread:  ([mutex/lock_event])
[0x00007ff530007720] Threads_lock - owner thread: 0x00007ff53016d000

Heap
 par new generation   total 471872K, used 329081K [0x0000000660000000, 0x0000000680000000, 0x0000000680000000)
  eden space 419456K,  77% used [0x0000000660000000, 0x0000000673b6fae8, 0x00000006799a0000)
  from space 52416K,  11% used [0x000000067ccd0000, 0x000000067d2be9e8, 0x0000000680000000)
  to   space 52416K,   0% used [0x00000006799a0000, 0x00000006799a0000, 0x000000067ccd0000)
 concurrent mark-sweep generation total 4138844K, used 330514K [0x0000000680000000, 0x000000077c9d7000, 0x00000007e0000000)
 concurrent-mark-sweep perm gen total 262144K, used 111186K [0x00000007e0000000, 0x00000007f0000000, 0x0000000800000000)

Card table byte_map: [0x00007ff5271fe000,0x00007ff527eff000] byte_map_base: 0x00007ff523efe000

Polling page: 0x00007ff5354ed000

Code Cache  [0x00007ff52c7a5000, 0x00007ff52dff5000, 0x00007ff52f7a5000)
 total_blobs=7826 nmethods=6993 adapters=783 free_code_cache=24627Kb largest_free_block=24872768

Compilation events (10 events):
Event: 318692.813 Thread 0x00007ff530b1f000 nmethod 8206 0x00007ff52dfd2790 code [0x00007ff52dfd2d80, 0x00007ff52dfd43b0]
Event: 318692.852 Thread 0x00007ff530b1c000 nmethod 8205 0x00007ff52ddbe310 code [0x00007ff52ddbebc0, 0x00007ff52ddc2790]
Event: 318803.361 Thread 0x00007ff530b1f000 8207 %           com.mysql.jdbc.ServerPreparedStatement::clearParametersInternal @ 11 (75 bytes)
Event: 318803.374 Thread 0x00007ff530b1f000 nmethod 8207% 0x00007ff52d7e7010 code [0x00007ff52d7e7160, 0x00007ff52d7e7418]
Event: 318803.390 Thread 0x00007ff530b1c000 8208             com.mysql.jdbc.ServerPreparedStatement::clearParametersInternal (75 bytes)
Event: 318803.399 Thread 0x00007ff530b1c000 nmethod 8208 0x00007ff52db7a650 code [0x00007ff52db7a7a0, 0x00007ff52db7a998]
Event: 318844.200 Thread 0x00007ff530b1f000 8209             com.alibaba.com.caucho.hessian.io.Hessian2Output::writeInt (200 bytes)
Event: 318844.213 Thread 0x00007ff530b1f000 nmethod 8209 0x00007ff52df12f90 code [0x00007ff52df13140, 0x00007ff52df136c8]
Event: 318853.574 Thread 0x00007ff530b1c000 8210             com.alibaba.druid.sql.visitor.ParameterizedOutputVisitorUtils::merge (426 bytes)
Event: 318853.657 Thread 0x00007ff530b1c000 nmethod 8210 0x00007ff52dfe0450 code [0x00007ff52dfe07c0, 0x00007ff52dfe1d20]

GC Heap History (10 events):
Event: 318751.619 GC heap before
{Heap before GC invocations=3618 (full 75):
 par new generation   total 471872K, used 421564K [0x0000000660000000, 0x0000000680000000, 0x0000000680000000)
  eden space 419456K,  99% used [0x0000000660000000, 0x00000006798f9978, 0x00000006799a0000)
  from space 52416K,   5% used [0x00000006799a0000, 0x0000000679c55a08, 0x000000067ccd0000)
  to   space 52416K,   0% used [0x000000067ccd0000, 0x000000067ccd0000, 0x0000000680000000)
 concurrent mark-sweep generation total 4138844K, used 328282K [0x0000000680000000, 0x000000077c9d7000, 0x00000007e0000000)
 concurrent-mark-sweep perm gen total 262144K, used 111182K [0x00000007e0000000, 0x00000007f0000000, 0x0000000800000000)
Event: 318751.646 GC heap after
Heap after GC invocations=3619 (full 75):
 par new generation   total 471872K, used 3247K [0x0000000660000000, 0x0000000680000000, 0x0000000680000000)
  eden space 419456K,   0% used [0x0000000660000000, 0x0000000660000000, 0x00000006799a0000)
  from space 52416K,   6% used [0x000000067ccd0000, 0x000000067cffbe18, 0x0000000680000000)
  to   space 52416K,   0% used [0x00000006799a0000, 0x00000006799a0000, 0x000000067ccd0000)
 concurrent mark-sweep generation total 4138844K, used 328514K [0x0000000680000000, 0x000000077c9d7000, 0x00000007e0000000)
 concurrent-mark-sweep perm gen total 262144K, used 111182K [0x00000007e0000000, 0x00000007f0000000, 0x0000000800000000)
}
Event: 318762.513 GC heap before
{Heap before GC invocations=3619 (full 75):
 par new generation   total 471872K, used 422703K [0x0000000660000000, 0x0000000680000000, 0x0000000680000000)
  eden space 419456K, 100% used [0x0000000660000000, 0x00000006799a0000, 0x00000006799a0000)
  from space 52416K,   6% used [0x000000067ccd0000, 0x000000067cffbe18, 0x0000000680000000)
  to   space 52416K,   0% used [0x00000006799a0000, 0x00000006799a0000, 0x000000067ccd0000)
 concurrent mark-sweep generation total 4138844K, used 328514K [0x0000000680000000, 0x000000077c9d7000, 0x00000007e0000000)
 concurrent-mark-sweep perm gen total 262144K, used 111183K [0x00000007e0000000, 0x00000007f0000000, 0x0000000800000000)
Event: 318762.539 GC heap after
Heap after GC invocations=3620 (full 75):
 par new generation   total 471872K, used 3663K [0x0000000660000000, 0x0000000680000000, 0x0000000680000000)
  eden space 419456K,   0% used [0x0000000660000000, 0x0000000660000000, 0x00000006799a0000)
  from space 52416K,   6% used [0x00000006799a0000, 0x0000000679d33d18, 0x000000067ccd0000)
  to   space 52416K,   0% used [0x000000067ccd0000, 0x000000067ccd0000, 0x0000000680000000)
 concurrent mark-sweep generation total 4138844K, used 328896K [0x0000000680000000, 0x000000077c9d7000, 0x00000007e0000000)
 concurrent-mark-sweep perm gen total 262144K, used 111183K [0x00000007e0000000, 0x00000007f0000000, 0x0000000800000000)
}
Event: 318790.679 GC heap before
{Heap before GC invocations=3620 (full 75):
 par new generation   total 471872K, used 423119K [0x0000000660000000, 0x0000000680000000, 0x0000000680000000)
  eden space 419456K, 100% used [0x0000000660000000, 0x00000006799a0000, 0x00000006799a0000)
  from space 52416K,   6% used [0x00000006799a0000, 0x0000000679d33d18, 0x000000067ccd0000)
  to   space 52416K,   0% used [0x000000067ccd0000, 0x000000067ccd0000, 0x0000000680000000)
 concurrent mark-sweep generation total 4138844K, used 328896K [0x0000000680000000, 0x000000077c9d7000, 0x00000007e0000000)
 concurrent-mark-sweep perm gen total 262144K, used 111184K [0x00000007e0000000, 0x00000007f0000000, 0x0000000800000000)
Event: 318790.710 GC heap after
Heap after GC invocations=3621 (full 75):
 par new generation   total 471872K, used 3362K [0x0000000660000000, 0x0000000680000000, 0x0000000680000000)
  eden space 419456K,   0% used [0x0000000660000000, 0x0000000660000000, 0x00000006799a0000)
  from space 52416K,   6% used [0x000000067ccd0000, 0x000000067d018a60, 0x0000000680000000)
  to   space 52416K,   0% used [0x00000006799a0000, 0x00000006799a0000, 0x000000067ccd0000)
 concurrent mark-sweep generation total 4138844K, used 329407K [0x0000000680000000, 0x000000077c9d7000, 0x00000007e0000000)
 concurrent-mark-sweep perm gen total 262144K, used 111184K [0x00000007e0000000, 0x00000007f0000000, 0x0000000800000000)
}
Event: 318814.186 GC heap before
{Heap before GC invocations=3621 (full 75):
 par new generation   total 471872K, used 422589K [0x0000000660000000, 0x0000000680000000, 0x0000000680000000)
  eden space 419456K,  99% used [0x0000000660000000, 0x00000006799669c8, 0x00000006799a0000)
  from space 52416K,   6% used [0x000000067ccd0000, 0x000000067d018a60, 0x0000000680000000)
  to   space 52416K,   0% used [0x00000006799a0000, 0x00000006799a0000, 0x000000067ccd0000)
 concurrent mark-sweep generation total 4138844K, used 329407K [0x0000000680000000, 0x000000077c9d7000, 0x00000007e0000000)
 concurrent-mark-sweep perm gen total 262144K, used 111185K [0x00000007e0000000, 0x00000007f0000000, 0x0000000800000000)
Event: 318814.219 GC heap after
Heap after GC invocations=3622 (full 75):
 par new generation   total 471872K, used 2636K [0x0000000660000000, 0x0000000680000000, 0x0000000680000000)
  eden space 419456K,   0% used [0x0000000660000000, 0x0000000660000000, 0x00000006799a0000)
  from space 52416K,   5% used [0x00000006799a0000, 0x0000000679c33288, 0x000000067ccd0000)
  to   space 52416K,   0% used [0x000000067ccd0000, 0x000000067ccd0000, 0x0000000680000000)
 concurrent mark-sweep generation total 4138844K, used 330080K [0x0000000680000000, 0x000000077c9d7000, 0x00000007e0000000)
 concurrent-mark-sweep perm gen total 262144K, used 111185K [0x00000007e0000000, 0x00000007f0000000, 0x0000000800000000)
}
Event: 318841.727 GC heap before
{Heap before GC invocations=3622 (full 75):
 par new generation   total 471872K, used 422092K [0x0000000660000000, 0x0000000680000000, 0x0000000680000000)
  eden space 419456K, 100% used [0x0000000660000000, 0x00000006799a0000, 0x00000006799a0000)
  from space 52416K,   5% used [0x00000006799a0000, 0x0000000679c33288, 0x000000067ccd0000)
  to   space 52416K,   0% used [0x000000067ccd0000, 0x000000067ccd0000, 0x0000000680000000)
 concurrent mark-sweep generation total 4138844K, used 330080K [0x0000000680000000, 0x000000077c9d7000, 0x00000007e0000000)
 concurrent-mark-sweep perm gen total 262144K, used 111186K [0x00000007e0000000, 0x00000007f0000000, 0x0000000800000000)
Event: 318841.757 GC heap after
Heap after GC invocations=3623 (full 75):
 par new generation   total 471872K, used 6074K [0x0000000660000000, 0x0000000680000000, 0x0000000680000000)
  eden space 419456K,   0% used [0x0000000660000000, 0x0000000660000000, 0x00000006799a0000)
  from space 52416K,  11% used [0x000000067ccd0000, 0x000000067d2be9e8, 0x0000000680000000)
  to   space 52416K,   0% used [0x00000006799a0000, 0x00000006799a0000, 0x000000067ccd0000)
 concurrent mark-sweep generation total 4138844K, used 330514K [0x0000000680000000, 0x000000077c9d7000, 0x00000007e0000000)
 concurrent-mark-sweep perm gen total 262144K, used 111186K [0x00000007e0000000, 0x00000007f0000000, 0x0000000800000000)
}

Deoptimization events (10 events):
Event: 318801.646 Thread 0x00007ff43c06a800 Uncommon trap: reason=class_check action=maybe_recompile pc=0x00007ff52d32ede0 method=com.alibaba.druid.filter.FilterChainImpl.preparedStatement_setLong(Lcom/alibaba/druid/proxy/jdbc/PreparedStatementProxy;IJ)V @ 33
Event: 318801.646 Thread 0x00007ff43c06a800 Uncommon trap: reason=class_check action=maybe_recompile pc=0x00007ff52d2c32a0 method=com.alibaba.druid.filter.FilterChainImpl.isWrapperFor(Ljava/sql/Wrapper;Ljava/lang/Class;)Z @ 36
Event: 318801.646 Thread 0x00007ff43c06a800 Uncommon trap: reason=class_check action=maybe_recompile pc=0x00007ff52da00bac method=com.mysql.jdbc.StatementImpl.isWrapperFor(Ljava/lang/Class;)Z @ 1
Event: 318801.646 Thread 0x00007ff43c06a800 Uncommon trap: reason=bimorphic action=maybe_recompile pc=0x00007ff52d5178e0 method=com.alibaba.druid.filter.FilterChainImpl.statement_getConnection(Lcom/alibaba/druid/proxy/jdbc/StatementProxy;)Ljava/sql/Connection; @ 29
Event: 318801.647 Thread 0x00007ff43c06a800 Uncommon trap: reason=class_check action=maybe_recompile pc=0x00007ff52dd8ab94 method=com.alibaba.druid.filter.FilterChainImpl.preparedStatement_executeQuery(Lcom/alibaba/druid/proxy/jdbc/PreparedStatementProxy;)Lcom/alibaba/druid/proxy/jdbc/ResultSetProx
Event: 318801.660 Thread 0x00007ff43c06a800 Uncommon trap: reason=bimorphic action=maybe_recompile pc=0x00007ff52d384a88 method=com.alibaba.druid.filter.FilterChainImpl.statement_getWarnings(Lcom/alibaba/druid/proxy/jdbc/StatementProxy;)Ljava/sql/SQLWarning; @ 29
Event: 318801.661 Thread 0x00007ff43c06a800 Uncommon trap: reason=bimorphic action=maybe_recompile pc=0x00007ff52d0f2d1c method=com.alibaba.druid.filter.FilterChainImpl.statement_clearWarnings(Lcom/alibaba/druid/proxy/jdbc/StatementProxy;)V @ 29
Event: 318801.661 Thread 0x00007ff43c06a800 Uncommon trap: reason=bimorphic action=maybe_recompile pc=0x00007ff52d3abd0c method=com.alibaba.druid.filter.FilterChainImpl.statement_getMaxRows(Lcom/alibaba/druid/proxy/jdbc/StatementProxy;)I @ 29
Event: 318801.661 Thread 0x00007ff43c06a800 Uncommon trap: reason=bimorphic action=maybe_recompile pc=0x00007ff52d1fd6cc method=com.alibaba.druid.filter.FilterChainImpl.statement_getQueryTimeout(Lcom/alibaba/druid/proxy/jdbc/StatementProxy;)I @ 29
Event: 318810.906 Thread 0x00007ff43c06e000 Uncommon trap: reason=bimorphic action=maybe_recompile pc=0x00007ff52d7f3930 method=com.alibaba.druid.filter.FilterChainImpl.statement_close(Lcom/alibaba/druid/proxy/jdbc/StatementProxy;)V @ 29

Internal exceptions (10 events):
Event: 318829.156 Thread 0x00007ff4f8001800 Threw 0x000000066e7caf30 at /HUDSON/workspace/7u-2-build-linux-amd64/jdk7u80/2329/hotspot/src/share/vm/prims/jvm.cpp:1319
Event: 318829.164 Thread 0x00007ff4f8001800 Threw 0x000000066e8599c0 at /HUDSON/workspace/7u-2-build-linux-amd64/jdk7u80/2329/hotspot/src/share/vm/prims/jvm.cpp:1319
Event: 318829.164 Thread 0x00007ff4f8001800 Threw 0x000000066e8655f0 at /HUDSON/workspace/7u-2-build-linux-amd64/jdk7u80/2329/hotspot/src/share/vm/prims/jvm.cpp:1319
Event: 318829.165 Thread 0x00007ff4f8001800 Threw 0x000000066e866188 at /HUDSON/workspace/7u-2-build-linux-amd64/jdk7u80/2329/hotspot/src/share/vm/prims/jvm.cpp:1319
Event: 318829.165 Thread 0x00007ff4f8001800 Threw 0x000000066e871d28 at /HUDSON/workspace/7u-2-build-linux-amd64/jdk7u80/2329/hotspot/src/share/vm/prims/jvm.cpp:1319
Event: 318829.165 Thread 0x00007ff4f8001800 Threw 0x000000066e872748 at /HUDSON/workspace/7u-2-build-linux-amd64/jdk7u80/2329/hotspot/src/share/vm/prims/jvm.cpp:1319
Event: 318829.165 Thread 0x00007ff4f8001800 Threw 0x000000066e878c98 at /HUDSON/workspace/7u-2-build-linux-amd64/jdk7u80/2329/hotspot/src/share/vm/prims/jvm.cpp:1319
Event: 318829.165 Thread 0x00007ff4f8001800 Threw 0x000000066e8795c0 at /HUDSON/workspace/7u-2-build-linux-amd64/jdk7u80/2329/hotspot/src/share/vm/prims/jvm.cpp:1319
Event: 318829.166 Thread 0x00007ff4f8001800 Threw 0x000000066e96ef60 at /HUDSON/workspace/7u-2-build-linux-amd64/jdk7u80/2329/hotspot/src/share/vm/prims/jvm.cpp:1319
Event: 318838.223 Thread 0x00007ff4ec01f000 Threw 0x0000000677463ae0 at /HUDSON/workspace/7u-2-build-linux-amd64/jdk7u80/2329/hotspot/src/share/vm/prims/jni.cpp:743

Events (10 events):
Event: 318841.758 Executing VM operation: GenCollectForAllocation done
Event: 318843.735 Executing VM operation: FindDeadlocks
Event: 318843.736 Executing VM operation: FindDeadlocks done
Event: 318848.737 Executing VM operation: FindDeadlocks
Event: 318848.739 Executing VM operation: FindDeadlocks done
Event: 318853.739 Executing VM operation: FindDeadlocks
Event: 318853.741 Executing VM operation: FindDeadlocks done
Event: 318858.741 Executing VM operation: FindDeadlocks
Event: 318858.743 Executing VM operation: FindDeadlocks done
Event: 318861.381 Executing VM operation: BulkRevokeBias


Dynamic libraries:
00400000-00401000 r-xp 00000000 fd:00 1849625                            /usr/java/jdk1.7.0_80/jre/bin/java
00600000-00601000 rw-p 00000000 fd:00 1849625                            /usr/java/jdk1.7.0_80/jre/bin/java
0125d000-0c693000 rw-p 00000000 00:00 0                                  [heap]
660000000-77c9d7000 rw-p 00000000 00:00 0 
77c9d7000-7e0000000 rw-p 00000000 00:00 0 
7e0000000-7f0000000 rw-p 00000000 00:00 0 
7f0000000-800000000 rw-p 00000000 00:00 0 
3090e00000-3090e20000 r-xp 00000000 fd:00 2228232                        /lib64/ld-2.12.so
309101f000-3091020000 r--p 0001f000 fd:00 2228232                        /lib64/ld-2.12.so
3091020000-3091021000 rw-p 00020000 fd:00 2228232                        /lib64/ld-2.12.so
3091021000-3091022000 rw-p 00000000 00:00 0 
3091200000-309138a000 r-xp 00000000 fd:00 2228250                        /lib64/libc-2.12.so
309138a000-309158a000 ---p 0018a000 fd:00 2228250                        /lib64/libc-2.12.so
309158a000-309158e000 r--p 0018a000 fd:00 2228250                        /lib64/libc-2.12.so
309158e000-3091590000 rw-p 0018e000 fd:00 2228250                        /lib64/libc-2.12.so
3091590000-3091594000 rw-p 00000000 00:00 0 
3091600000-3091617000 r-xp 00000000 fd:00 2228284                        /lib64/libpthread-2.12.so
3091617000-3091817000 ---p 00017000 fd:00 2228284                        /lib64/libpthread-2.12.so
3091817000-3091818000 r--p 00017000 fd:00 2228284                        /lib64/libpthread-2.12.so
3091818000-3091819000 rw-p 00018000 fd:00 2228284                        /lib64/libpthread-2.12.so
3091819000-309181d000 rw-p 00000000 00:00 0 
3091a00000-3091a02000 r-xp 00000000 fd:00 2228296                        /lib64/libdl-2.12.so
3091a02000-3091c02000 ---p 00002000 fd:00 2228296                        /lib64/libdl-2.12.so
3091c02000-3091c03000 r--p 00002000 fd:00 2228296                        /lib64/libdl-2.12.so
3091c03000-3091c04000 rw-p 00003000 fd:00 2228296                        /lib64/libdl-2.12.so
3091e00000-3091e07000 r-xp 00000000 fd:00 2228299                        /lib64/librt-2.12.so
3091e07000-3092006000 ---p 00007000 fd:00 2228299                        /lib64/librt-2.12.so
3092006000-3092007000 r--p 00006000 fd:00 2228299                        /lib64/librt-2.12.so
3092007000-3092008000 rw-p 00007000 fd:00 2228299                        /lib64/librt-2.12.so
3092200000-3092215000 r-xp 00000000 fd:00 2228320                        /lib64/libz.so.1.2.3
3092215000-3092414000 ---p 00015000 fd:00 2228320                        /lib64/libz.so.1.2.3
3092414000-3092415000 r--p 00014000 fd:00 2228320                        /lib64/libz.so.1.2.3
3092415000-3092416000 rw-p 00015000 fd:00 2228320                        /lib64/libz.so.1.2.3
3092600000-3092683000 r-xp 00000000 fd:00 2228297                        /lib64/libm-2.12.so
3092683000-3092882000 ---p 00083000 fd:00 2228297                        /lib64/libm-2.12.so
3092882000-3092883000 r--p 00082000 fd:00 2228297                        /lib64/libm-2.12.so
3092883000-3092884000 rw-p 00083000 fd:00 2228297                        /lib64/libm-2.12.so
3092a00000-3092b15000 r-xp 00000000 fd:00 2228305                        /lib64/libglib-2.0.so.0.2800.8
3092b15000-3092d15000 ---p 00115000 fd:00 2228305                        /lib64/libglib-2.0.so.0.2800.8
3092d15000-3092d16000 rw-p 00115000 fd:00 2228305                        /lib64/libglib-2.0.so.0.2800.8
3092d16000-3092d17000 rw-p 00000000 00:00 0 
3092e00000-3092e1d000 r-xp 00000000 fd:00 2228322                        /lib64/libselinux.so.1
3092e1d000-309301c000 ---p 0001d000 fd:00 2228322                        /lib64/libselinux.so.1
309301c000-309301d000 r--p 0001c000 fd:00 2228322                        /lib64/libselinux.so.1
309301d000-309301e000 rw-p 0001d000 fd:00 2228322                        /lib64/libselinux.so.1
309301e000-309301f000 rw-p 00000000 00:00 0 
3093200000-3093216000 r-xp 00000000 fd:00 2228316                        /lib64/libresolv-2.12.so
3093216000-3093416000 ---p 00016000 fd:00 2228316                        /lib64/libresolv-2.12.so
3093416000-3093417000 r--p 00016000 fd:00 2228316                        /lib64/libresolv-2.12.so
3093417000-3093418000 rw-p 00017000 fd:00 2228316                        /lib64/libresolv-2.12.so
3093418000-309341a000 rw-p 00000000 00:00 0 
3093a00000-3093a16000 r-xp 00000000 fd:00 2228298                        /lib64/libgcc_s-4.4.7-20120601.so.1
3093a16000-3093c15000 ---p 00016000 fd:00 2228298                        /lib64/libgcc_s-4.4.7-20120601.so.1
3093c15000-3093c16000 rw-p 00015000 fd:00 2228298                        /lib64/libgcc_s-4.4.7-20120601.so.1
3093e00000-3093e04000 r-xp 00000000 fd:00 2228307                        /lib64/libgthread-2.0.so.0.2800.8
3093e04000-3094003000 ---p 00004000 fd:00 2228307                        /lib64/libgthread-2.0.so.0.2800.8
3094003000-3094004000 rw-p 00003000 fd:00 2228307                        /lib64/libgthread-2.0.so.0.2800.8
3094200000-309424a000 r-xp 00000000 fd:00 2228312                        /lib64/libgobject-2.0.so.0.2800.8
309424a000-3094449000 ---p 0004a000 fd:00 2228312                        /lib64/libgobject-2.0.so.0.2800.8
3094449000-309444b000 rw-p 00049000 fd:00 2228312                        /lib64/libgobject-2.0.so.0.2800.8
309444b000-309444c000 rw-p 00000000 00:00 0 
3094a00000-3094b14000 r-xp 00000000 fd:00 2228324                        /lib64/libgio-2.0.so.0.2800.8
3094b14000-3094d13000 ---p 00114000 fd:00 2228324                        /lib64/libgio-2.0.so.0.2800.8
3094d13000-3094d18000 rw-p 00113000 fd:00 2228324                        /lib64/libgio-2.0.so.0.2800.8
3094d18000-3094d1a000 rw-p 00000000 00:00 0 
3094e00000-3094e02000 r-xp 00000000 fd:00 1835018                        /usr/lib64/libXau.so.6.0.0
3094e02000-3095002000 ---p 00002000 fd:00 1835018                        /usr/lib64/libXau.so.6.0.0
3095002000-3095003000 rw-p 00002000 fd:00 1835018                        /usr/lib64/libXau.so.6.0.0
3095200000-309521e000 r-xp 00000000 fd:00 1835019                        /usr/lib64/libxcb.so.1.1.0
309521e000-309541e000 ---p 0001e000 fd:00 1835019                        /usr/lib64/libxcb.so.1.1.0
309541e000-309541f000 rw-p 0001e000 fd:00 1835019                        /usr/lib64/libxcb.so.1.1.0
3095600000-3095737000 r-xp 00000000 fd:00 1835020                        /usr/lib64/libX11.so.6.3.0
3095737000-3095937000 ---p 00137000 fd:00 1835020                        /usr/lib64/libX11.so.6.3.0
3095937000-309593d000 rw-p 00137000 fd:00 1835020                        /usr/lib64/libX11.so.6.3.0
3095a00000-3095a98000 r-xp 00000000 fd:00 1837285                        /usr/lib64/libfreetype.so.6.3.22
3095a98000-3095c97000 ---p 00098000 fd:00 1837285                        /usr/lib64/libfreetype.so.6.3.22
3095c97000-3095c9d000 rw-p 00097000 fd:00 1837285                        /usr/lib64/libfreetype.so.6.3.22
3095e00000-3095e34000 r-xp 00000000 fd:00 1837312                        /usr/lib64/libfontconfig.so.1.4.4
3095e34000-3096034000 ---p 00034000 fd:00 1837312                        /usr/lib64/libfontconfig.so.1.4.4
3096034000-3096036000 rw-p 00034000 fd:00 1837312                        /usr/lib64/libfontconfig.so.1.4.4
3096200000-3096203000 r-xp 00000000 fd:00 2228314                        /lib64/libgmodule-2.0.so.0.2800.8
3096203000-3096402000 ---p 00003000 fd:00 2228314                        /lib64/libgmodule-2.0.so.0.2800.8
3096402000-3096403000 rw-p 00002000 fd:00 2228314                        /lib64/libgmodule-2.0.so.0.2800.8
3097e00000-3097e26000 r-xp 00000000 fd:00 2229772                        /lib64/libexpat.so.1.5.2
3097e26000-3098025000 ---p 00026000 fd:00 2229772                        /lib64/libexpat.so.1.5.2
3098025000-3098028000 rw-p 00025000 fd:00 2229772                        /lib64/libexpat.so.1.5.2
3098a00000-3098a25000 r-xp 00000000 fd:00 1841228                        /usr/lib64/libpng12.so.0.49.0
3098a25000-3098c25000 ---p 00025000 fd:00 1841228                        /usr/lib64/libpng12.so.0.49.0
3098c25000-3098c26000 rw-p 00025000 fd:00 1841228                        /usr/lib64/libpng12.so.0.49.0
3099a00000-3099a09000 r-xp 00000000 fd:00 1837345                        /usr/lib64/libXrender.so.1.3.0
3099a09000-3099c08000 ---p 00009000 fd:00 1837345                        /usr/lib64/libXrender.so.1.3.0
3099c08000-3099c09000 rw-p 00008000 fd:00 1837345                        /usr/lib64/libXrender.so.1.3.0
309a600000-309a611000 r-xp 00000000 fd:00 1837287                        /usr/lib64/libXext.so.6.4.0
309a611000-309a811000 ---p 00011000 fd:00 1837287                        /usr/lib64/libXext.so.6.4.0
309a811000-309a812000 rw-p 00011000 fd:00 1837287                        /usr/lib64/libXext.so.6.4.0
309b200000-309b20f000 r-xp 00000000 fd:00 1839048                        /usr/lib64/libXi.so.6.1.0
309b20f000-309b40e000 ---p 0000f000 fd:00 1839048                        /usr/lib64/libXi.so.6.1.0
309b40e000-309b40f000 rw-p 0000e000 fd:00 1839048                        /usr/lib64/libXi.so.6.1.0
309b600000-309b609000 r-xp 00000000 fd:00 1839043                        /usr/lib64/libXrandr.so.2.2.0
309b609000-309b808000 ---p 00009000 fd:00 1839043                        /usr/lib64/libXrandr.so.2.2.0
309b808000-309b809000 rw-p 00008000 fd:00 1839043                        /usr/lib64/libXrandr.so.2.2.0
309ba00000-309ba20000 r-xp 00000000 fd:00 1839091                        /usr/lib64/libgdk_pixbuf-2.0.so.0.2400.1
309ba20000-309bc20000 ---p 00020000 fd:00 1839091                        /usr/lib64/libgdk_pixbuf-2.0.so.0.2400.1
309bc20000-309bc21000 rw-p 00020000 fd:00 1839091                        /usr/lib64/libgdk_pixbuf-2.0.so.0.2400.1
309be00000-309be02000 r-xp 00000000 fd:00 1841816                        /usr/lib64/libXinerama.so.1.0.0
309be02000-309c001000 ---p 00002000 fd:00 1841816                        /usr/lib64/libXinerama.so.1.0.0
309c001000-309c002000 rw-p 00001000 fd:00 1841816                        /usr/lib64/libXinerama.so.1.0.0
309c200000-309c209000 r-xp 00000000 fd:00 1839054                        /usr/lib64/libXcursor.so.1.0.2
309c209000-309c409000 ---p 00009000 fd:00 1839054                        /usr/lib64/libXcursor.so.1.0.2
309c409000-309c40a000 rw-p 00009000 fd:00 1839054                        /usr/lib64/libXcursor.so.1.0.2
309c600000-309c605000 r-xp 00000000 fd:00 1839053                        /usr/lib64/libXfixes.so.3.1.0
309c605000-309c804000 ---p 00005000 fd:00 1839053                        /usr/lib64/libXfixes.so.3.1.0
309c804000-309c805000 rw-p 00004000 fd:00 1839053                        /usr/lib64/libXfixes.so.3.1.0
309ca00000-309ca76000 r-xp 00000000 fd:00 1839041                        /usr/lib64/libcairo.so.2.10800.8
309ca76000-309cc76000 ---p 00076000 fd:00 1839041                        /usr/lib64/libcairo.so.2.10800.8
309cc76000-309cc79000 rw-p 00076000 fd:00 1839041                        /usr/lib64/libcairo.so.2.10800.8
309ce00000-309ce0b000 r-xp 00000000 fd:00 1841818                        /usr/lib64/libpangocairo-1.0.so.0.2800.1
309ce0b000-309d00b000 ---p 0000b000 fd:00 1841818                        /usr/lib64/libpangocairo-1.0.so.0.2800.1
309d00b000-309d00c000 rw-p 0000b000 fd:00 1841818                        /usr/lib64/libpangocairo-1.0.so.0.2800.1
309d200000-309d248000 r-xp 00000000 fd:00 1841229                        /usr/lib64/libpango-1.0.so.0.2800.1
309d248000-309d448000 ---p 00048000 fd:00 1841229                        /usr/lib64/libpango-1.0.so.0.2800.1
309d448000-309d44b000 rw-p 00048000 fd:00 1841229                        /usr/lib64/libpango-1.0.so.0.2800.1
309d600000-309d62a000 r-xp 00000000 fd:00 1841814                        /usr/lib64/libpangoft2-1.0.so.0.2800.1
309d62a000-309d829000 ---p 0002a000 fd:00 1841814                        /usr/lib64/libpangoft2-1.0.so.0.2800.1
309d829000-309d82b000 rw-p 00029000 fd:00 1841814                        /usr/lib64/libpangoft2-1.0.so.0.2800.1
309da00000-309daa9000 r-xp 00000000 fd:00 1839341                        /usr/lib64/libpixman-1.so.0.32.8
309daa9000-309dca8000 ---p 000a9000 fd:00 1839341                        /usr/lib64/libpixman-1.so.0.32.8
309dca8000-309dcb0000 rw-p 000a8000 fd:00 1839341                        /usr/lib64/libpixman-1.so.0.32.8
309e200000-309e2bb000 r-xp 00000000 fd:00 1839001                        /usr/lib64/libgdk-x11-2.0.so.0.2400.23
309e2bb000-309e4bb000 ---p 000bb000 fd:00 1839001                        /usr/lib64/libgdk-x11-2.0.so.0.2400.23
309e4bb000-309e4c0000 rw-p 000bb000 fd:00 1839001                        /usr/lib64/libgdk-x11-2.0.so.0.2400.23
309e600000-309ea73000 r-xp 00000000 fd:00 1842913                        /usr/lib64/libgtk-x11-2.0.so.0.2400.23
309ea73000-309ec73000 ---p 00473000 fd:00 1842913                        /usr/lib64/libgtk-x11-2.0.so.0.2400.23
309ec73000-309ec7e000 rw-p 00473000 fd:00 1842913                        /usr/lib64/libgtk-x11-2.0.so.0.2400.23
309ec7e000-309ec80000 rw-p 00000000 00:00 0 
309ee00000-309ee02000 r-xp 00000000 fd:00 1842912                        /usr/lib64/libXdamage.so.1.1.0
309ee02000-309f001000 ---p 00002000 fd:00 1842912                        /usr/lib64/libXdamage.so.1.1.0
309f001000-309f002000 rw-p 00001000 fd:00 1842912                        /usr/lib64/libXdamage.so.1.1.0
309f200000-309f202000 r-xp 00000000 fd:00 1839046                        /usr/lib64/libXcomposite.so.1.0.0
309f202000-309f401000 ---p 00002000 fd:00 1839046                        /usr/lib64/libXcomposite.so.1.0.0
309f401000-309f402000 rw-p 00001000 fd:00 1839046                        /usr/lib64/libXcomposite.so.1.0.0
309fa00000-309fa1e000 r-xp 00000000 fd:00 1841831                        /usr/lib64/libatk-1.0.so.0.3009.1
309fa1e000-309fc1e000 ---p 0001e000 fd:00 1841831                        /usr/lib64/libatk-1.0.so.0.3009.1
309fc1e000-309fc21000 rw-p 0001e000 fd:00 1841831                        /usr/lib64/libatk-1.0.so.0.3009.1
311b200000-311b2e8000 r-xp 00000000 fd:00 1859080                        /usr/lib64/libstdc++.so.6.0.17
311b2e8000-311b4e8000 ---p 000e8000 fd:00 1859080                        /usr/lib64/libstdc++.so.6.0.17
311b4e8000-311b4f0000 r--p 000e8000 fd:00 1859080                        /usr/lib64/libstdc++.so.6.0.17
311b4f0000-311b4f2000 rw-p 000f0000 fd:00 1859080                        /usr/lib64/libstdc++.so.6.0.17
311b4f2000-311b507000 rw-p 00000000 00:00 0 
7ff354000000-7ff357331000 rw-p 00000000 00:00 0 
7ff357331000-7ff358000000 ---p 00000000 00:00 0 
7ff3cc000000-7ff3cff85000 rw-p 00000000 00:00 0 
7ff3cff85000-7ff3d0000000 ---p 00000000 00:00 0 
7ff3d0000000-7ff3d326f000 rw-p 00000000 00:00 0 
7ff3d326f000-7ff3d4000000 ---p 00000000 00:00 0 
7ff3d4000000-7ff3d7891000 rw-p 00000000 00:00 0 
7ff3d7891000-7ff3d8000000 ---p 00000000 00:00 0 
7ff3d8000000-7ff3dbfd2000 rw-p 00000000 00:00 0 
7ff3dbfd2000-7ff3dc000000 ---p 00000000 00:00 0 
7ff3e0000000-7ff3e3900000 rw-p 00000000 00:00 0 
7ff3e3900000-7ff3e4000000 ---p 00000000 00:00 0 
7ff3e8000000-7ff3eb1c6000 rw-p 00000000 00:00 0 
7ff3eb1c6000-7ff3ec000000 ---p 00000000 00:00 0 
7ff3f0000000-7ff3f31c6000 rw-p 00000000 00:00 0 
7ff3f31c6000-7ff3f4000000 ---p 00000000 00:00 0 
7ff3f8000000-7ff3fba16000 rw-p 00000000 00:00 0 
7ff3fba16000-7ff3fc000000 ---p 00000000 00:00 0 
7ff3fc6c7000-7ff3fc6ca000 ---p 00000000 00:00 0 
7ff3fc6ca000-7ff3fc7c8000 rwxp 00000000 00:00 0 
7ff3fcbcc000-7ff3fcbcf000 ---p 00000000 00:00 0 
7ff3fcbcf000-7ff3fcccd000 rwxp 00000000 00:00 0 
7ff3fcdce000-7ff3fcdd1000 ---p 00000000 00:00 0 
7ff3fcdd1000-7ff3fcecf000 rwxp 00000000 00:00 0 
7ff3fcfd0000-7ff3fcfd3000 ---p 00000000 00:00 0 
7ff3fcfd3000-7ff3fd0d1000 rwxp 00000000 00:00 0 
7ff3fd8d9000-7ff3fd8dc000 ---p 00000000 00:00 0 
7ff3fd8dc000-7ff3fd9da000 rwxp 00000000 00:00 0 
7ff3fdedf000-7ff3fdee2000 ---p 00000000 00:00 0 
7ff3fdee2000-7ff3fdfe0000 rwxp 00000000 00:00 0 
7ff3fdfe0000-7ff3fdfe3000 ---p 00000000 00:00 0 
7ff3fdfe3000-7ff3fe0e1000 rwxp 00000000 00:00 0 
7ff3fe1e2000-7ff3fe1e5000 ---p 00000000 00:00 0 
7ff3fe1e5000-7ff3fe2e3000 rwxp 00000000 00:00 0 
7ff3fe2e3000-7ff3fe2e6000 ---p 00000000 00:00 0 
7ff3fe2e6000-7ff3fe3e4000 rwxp 00000000 00:00 0 
7ff3fe6e7000-7ff3fe6ea000 ---p 00000000 00:00 0 
7ff3fe6ea000-7ff3fe7e8000 rwxp 00000000 00:00 0 
7ff3fe7e8000-7ff3fe7eb000 ---p 00000000 00:00 0 
7ff3fe7eb000-7ff3fe8e9000 rwxp 00000000 00:00 0 
7ff3feaeb000-7ff3feaee000 ---p 00000000 00:00 0 
7ff3feaee000-7ff3febec000 rwxp 00000000 00:00 0 
7ff3febec000-7ff3febef000 ---p 00000000 00:00 0 
7ff3febef000-7ff3feced000 rwxp 00000000 00:00 0 
7ff3ff2f3000-7ff3ff2f6000 ---p 00000000 00:00 0 
7ff3ff2f6000-7ff3ff3f4000 rwxp 00000000 00:00 0 
7ff3ff3f4000-7ff3ff3f7000 ---p 00000000 00:00 0 
7ff3ff3f7000-7ff3ff4f5000 rwxp 00000000 00:00 0 
7ff3ff4f5000-7ff3ff4f8000 ---p 00000000 00:00 0 
7ff3ff4f8000-7ff3ff5f6000 rwxp 00000000 00:00 0 
7ff3ff5f6000-7ff3ff5f9000 ---p 00000000 00:00 0 
7ff3ff5f9000-7ff3ff6f7000 rwxp 00000000 00:00 0 
7ff3ffbfc000-7ff3ffbff000 ---p 00000000 00:00 0 
7ff3ffbff000-7ff3ffcfd000 rwxp 00000000 00:00 0 
7ff3ffdfe000-7ff3ffe01000 ---p 00000000 00:00 0 
7ff3ffe01000-7ff3ffeff000 rwxp 00000000 00:00 0 
7ff3ffeff000-7ff3fff02000 ---p 00000000 00:00 0 
7ff3fff02000-7ff400000000 rwxp 00000000 00:00 0 
7ff400000000-7ff403f5a000 rw-p 00000000 00:00 0 
7ff403f5a000-7ff404000000 ---p 00000000 00:00 0 
7ff404073000-7ff404076000 ---p 00000000 00:00 0 
7ff404076000-7ff404174000 rwxp 00000000 00:00 0 
7ff404174000-7ff404177000 ---p 00000000 00:00 0 
7ff404177000-7ff404275000 rwxp 00000000 00:00 0 
7ff404578000-7ff40457b000 ---p 00000000 00:00 0 
7ff40457b000-7ff404679000 rwxp 00000000 00:00 0 
7ff40497c000-7ff40497f000 ---p 00000000 00:00 0 
7ff40497f000-7ff404a7d000 rwxp 00000000 00:00 0 
7ff404a7d000-7ff404a80000 ---p 00000000 00:00 0 
7ff404a80000-7ff404b7e000 rwxp 00000000 00:00 0 
7ff404b7e000-7ff404b81000 ---p 00000000 00:00 0 
7ff404b81000-7ff404c7f000 rwxp 00000000 00:00 0 
7ff404c7f000-7ff404c82000 ---p 00000000 00:00 0 
7ff404c82000-7ff404d80000 rwxp 00000000 00:00 0 
7ff404f82000-7ff404f85000 ---p 00000000 00:00 0 
7ff404f85000-7ff405083000 rwxp 00000000 00:00 0 
7ff405689000-7ff40568c000 ---p 00000000 00:00 0 
7ff40568c000-7ff40578a000 rwxp 00000000 00:00 0 
7ff40588b000-7ff40588e000 ---p 00000000 00:00 0 
7ff40588e000-7ff40598c000 rwxp 00000000 00:00 0 
7ff40598c000-7ff40598d000 ---p 00000000 00:00 0 
7ff40598d000-7ff40638d000 rwxp 00000000 00:00 0 
7ff40638d000-7ff40638e000 ---p 00000000 00:00 0 
7ff40638e000-7ff406d8e000 rwxp 00000000 00:00 0 
7ff406d8e000-7ff406d8f000 ---p 00000000 00:00 0 
7ff406d8f000-7ff40778f000 rwxp 00000000 00:00 0 
7ff40778f000-7ff407790000 ---p 00000000 00:00 0 
7ff407790000-7ff408190000 rwxp 00000000 00:00 0 
7ff408190000-7ff408191000 ---p 00000000 00:00 0 
7ff408191000-7ff408b91000 rwxp 00000000 00:00 0 
7ff408b91000-7ff408b92000 ---p 00000000 00:00 0 
7ff408b92000-7ff409592000 rwxp 00000000 00:00 0 
7ff409592000-7ff409593000 ---p 00000000 00:00 0 
7ff409593000-7ff409f93000 rwxp 00000000 00:00 0 
7ff409f93000-7ff409f94000 ---p 00000000 00:00 0 
7ff409f94000-7ff40a994000 rwxp 00000000 00:00 0 
7ff40aba3000-7ff40aba6000 ---p 00000000 00:00 0 
7ff40aba6000-7ff40aca4000 rwxp 00000000 00:00 0 
7ff40ada5000-7ff40ada8000 ---p 00000000 00:00 0 
7ff40ada8000-7ff40aea6000 rwxp 00000000 00:00 0 
7ff40b2aa000-7ff40b2ad000 ---p 00000000 00:00 0 
7ff40b2ad000-7ff40b3ab000 rwxp 00000000 00:00 0 
7ff40bab2000-7ff40bab5000 ---p 00000000 00:00 0 
7ff40bab5000-7ff40bbb3000 rwxp 00000000 00:00 0 
7ff40bbb3000-7ff40bc8c000 r-xp 00000000 fd:00 1849682                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libmlib_image.so
7ff40bc8c000-7ff40be8b000 ---p 000d9000 fd:00 1849682                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libmlib_image.so
7ff40be8b000-7ff40be8c000 rw-p 000d8000 fd:00 1849682                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libmlib_image.so
7ff40c08e000-7ff40c091000 ---p 00000000 00:00 0 
7ff40c091000-7ff40c18f000 rwxp 00000000 00:00 0 
7ff40c33c000-7ff40c391000 r-xp 00000000 fd:00 1849680                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libkcms.so
7ff40c391000-7ff40c591000 ---p 00055000 fd:00 1849680                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libkcms.so
7ff40c591000-7ff40c593000 rw-p 00055000 fd:00 1849680                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libkcms.so
7ff40c593000-7ff40c596000 ---p 00000000 00:00 0 
7ff40c596000-7ff40c694000 rwxp 00000000 00:00 0 
7ff40c694000-7ff40c697000 ---p 00000000 00:00 0 
7ff40c697000-7ff40c795000 rwxp 00000000 00:00 0 
7ff40c795000-7ff40c798000 ---p 00000000 00:00 0 
7ff40c798000-7ff40c896000 rwxp 00000000 00:00 0 
7ff40ca98000-7ff40d4ea000 r-xp 00000000 fd:00 525647                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_core.so.3.0.0
7ff40d4ea000-7ff40d6e9000 ---p 00a52000 fd:00 525647                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_core.so.3.0.0
7ff40d6e9000-7ff40d724000 rw-p 00a51000 fd:00 525647                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_core.so.3.0.0
7ff40d724000-7ff40d727000 rw-p 00000000 00:00 0 
7ff40d727000-7ff40e3ee000 r-xp 00000000 fd:00 525653                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_imgproc.so.3.0.0
7ff40e3ee000-7ff40e5ee000 ---p 00cc7000 fd:00 525653                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_imgproc.so.3.0.0
7ff40e5ee000-7ff40e613000 rw-p 00cc7000 fd:00 525653                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_imgproc.so.3.0.0
7ff40e613000-7ff40e6a9000 rw-p 00000000 00:00 0 
7ff40e6a9000-7ff40ea1d000 r-xp 00000000 fd:00 525639                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_imgcodecs.so.3.0.0
7ff40ea1d000-7ff40ec1c000 ---p 00374000 fd:00 525639                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_imgcodecs.so.3.0.0
7ff40ec1c000-7ff40ec2c000 rw-p 00373000 fd:00 525639                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_imgcodecs.so.3.0.0
7ff40ec2c000-7ff40ec37000 rw-p 00000000 00:00 0 
7ff40ec37000-7ff40ec58000 r-xp 00000000 fd:00 525631                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_videoio.so.3.0.0
7ff40ec58000-7ff40ee58000 ---p 00021000 fd:00 525631                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_videoio.so.3.0.0
7ff40ee58000-7ff40ee59000 rw-p 00021000 fd:00 525631                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_videoio.so.3.0.0
7ff40ee59000-7ff40ee5c000 rw-p 00000000 00:00 0 
7ff40ee5c000-7ff40ee67000 r-xp 00000000 fd:00 525656                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_highgui.so.3.0.0
7ff40ee67000-7ff40f067000 ---p 0000b000 fd:00 525656                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_highgui.so.3.0.0
7ff40f067000-7ff40f068000 rw-p 0000b000 fd:00 525656                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_highgui.so.3.0.0
7ff40f068000-7ff40f11f000 r-xp 00000000 fd:00 525658                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_ml.so.3.0.0
7ff40f11f000-7ff40f31e000 ---p 000b7000 fd:00 525658                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_ml.so.3.0.0
7ff40f31e000-7ff40f322000 rw-p 000b6000 fd:00 525658                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_ml.so.3.0.0
7ff40f322000-7ff40f37a000 r-xp 00000000 fd:00 525678                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_flann.so.3.0.0
7ff40f37a000-7ff40f57a000 ---p 00058000 fd:00 525678                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_flann.so.3.0.0
7ff40f57a000-7ff40f57d000 rw-p 00058000 fd:00 525678                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_flann.so.3.0.0
7ff40f57d000-7ff40f64d000 r-xp 00000000 fd:00 525677                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_features2d.so.3.0.0
7ff40f64d000-7ff40f84c000 ---p 000d0000 fd:00 525677                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_features2d.so.3.0.0
7ff40f84c000-7ff40f853000 rw-p 000cf000 fd:00 525677                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_features2d.so.3.0.0
7ff40f853000-7ff40f9bb000 r-xp 00000000 fd:00 525652                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_calib3d.so.3.0.0
7ff40f9bb000-7ff40fbba000 ---p 00168000 fd:00 525652                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_calib3d.so.3.0.0
7ff40fbba000-7ff40fbbd000 rw-p 00167000 fd:00 525652                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_calib3d.so.3.0.0
7ff40fbbd000-7ff40fc29000 r-xp 00000000 fd:00 525650                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_objdetect.so.3.0.0
7ff40fc29000-7ff40fe29000 ---p 0006c000 fd:00 525650                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_objdetect.so.3.0.0
7ff40fe29000-7ff40fe2b000 rw-p 0006c000 fd:00 525650                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_objdetect.so.3.0.0
7ff40fe2b000-7ff40ffa8000 r-xp 00000000 fd:00 525659                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_video.so.3.0.0
7ff40ffa8000-7ff4101a8000 ---p 0017d000 fd:00 525659                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_video.so.3.0.0
7ff4101a8000-7ff4101ac000 rw-p 0017d000 fd:00 525659                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_video.so.3.0.0
7ff4101ac000-7ff41039b000 r-xp 00000000 fd:00 525660                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_photo.so.3.0.0
7ff41039b000-7ff41059b000 ---p 001ef000 fd:00 525660                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_photo.so.3.0.0
7ff41059b000-7ff4105a1000 rw-p 001ef000 fd:00 525660                     /myfolder/opencv_tools/opencv-3.0.0/build/lib/libopencv_photo.so.3.0.0
7ff4105a1000-7ff41064e000 r-xp 00000000 fd:00 525591                     /myfolder/opencv_tools/opencv-3.0.0/build/share/OpenCV/java/libopencv_java300.so
7ff41064e000-7ff41084e000 ---p 000ad000 fd:00 525591                     /myfolder/opencv_tools/opencv-3.0.0/build/share/OpenCV/java/libopencv_java300.so
7ff41084e000-7ff410850000 rw-p 000ad000 fd:00 525591                     /myfolder/opencv_tools/opencv-3.0.0/build/share/OpenCV/java/libopencv_java300.so
7ff410850000-7ff410853000 ---p 00000000 00:00 0 
7ff410853000-7ff410951000 rwxp 00000000 00:00 0 
7ff410951000-7ff41098b000 r-xp 00000000 fd:00 1849675                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libjpeg.so
7ff41098b000-7ff410b8b000 ---p 0003a000 fd:00 1849675                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libjpeg.so
7ff410b8b000-7ff410b8c000 rw-p 0003a000 fd:00 1849675                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libjpeg.so
7ff410c8d000-7ff418000000 rwxp 00000000 00:00 0 
7ff418000000-7ff41bcf6000 rw-p 00000000 00:00 0 
7ff41bcf6000-7ff41c000000 ---p 00000000 00:00 0 
7ff41c0c1000-7ff420000000 rwxp 00000000 00:00 0 
7ff420000000-7ff423fc2000 rw-p 00000000 00:00 0 
7ff423fc2000-7ff424000000 ---p 00000000 00:00 0 
7ff424000000-7ff427fd9000 rw-p 00000000 00:00 0 
7ff427fd9000-7ff428000000 ---p 00000000 00:00 0 
7ff428000000-7ff42beb5000 rw-p 00000000 00:00 0 
7ff42beb5000-7ff42c000000 ---p 00000000 00:00 0 
7ff42c000000-7ff42ff89000 rw-p 00000000 00:00 0 
7ff42ff89000-7ff430000000 ---p 00000000 00:00 0 
7ff430000000-7ff433f50000 rw-p 00000000 00:00 0 
7ff433f50000-7ff434000000 ---p 00000000 00:00 0 
7ff434000000-7ff4340e7000 rw-p 00000000 00:00 0 
7ff4340e7000-7ff438000000 ---p 00000000 00:00 0 
7ff438000000-7ff438021000 rw-p 00000000 00:00 0 
7ff438021000-7ff43c000000 ---p 00000000 00:00 0 
7ff43c000000-7ff43c106000 rw-p 00000000 00:00 0 
7ff43c106000-7ff440000000 ---p 00000000 00:00 0 
7ff440000000-7ff440021000 rw-p 00000000 00:00 0 
7ff440021000-7ff444000000 ---p 00000000 00:00 0 
7ff444000000-7ff44402f000 rw-p 00000000 00:00 0 
7ff44402f000-7ff448000000 ---p 00000000 00:00 0 
7ff448000000-7ff448021000 rw-p 00000000 00:00 0 
7ff448021000-7ff44c000000 ---p 00000000 00:00 0 
7ff44c000000-7ff44c199000 rw-p 00000000 00:00 0 
7ff44c199000-7ff450000000 ---p 00000000 00:00 0 
7ff450000000-7ff450030000 rw-p 00000000 00:00 0 
7ff450030000-7ff454000000 ---p 00000000 00:00 0 
7ff454000000-7ff454021000 rw-p 00000000 00:00 0 
7ff454021000-7ff458000000 ---p 00000000 00:00 0 
7ff458000000-7ff45803f000 rw-p 00000000 00:00 0 
7ff45803f000-7ff45c000000 ---p 00000000 00:00 0 
7ff45c000000-7ff45c11d000 rw-p 00000000 00:00 0 
7ff45c11d000-7ff460000000 ---p 00000000 00:00 0 
7ff460000000-7ff46002f000 rw-p 00000000 00:00 0 
7ff46002f000-7ff464000000 ---p 00000000 00:00 0 
7ff464000000-7ff464021000 rw-p 00000000 00:00 0 
7ff464021000-7ff468000000 ---p 00000000 00:00 0 
7ff468000000-7ff468058000 rw-p 00000000 00:00 0 
7ff468058000-7ff46c000000 ---p 00000000 00:00 0 
7ff46c000000-7ff46c021000 rw-p 00000000 00:00 0 
7ff46c021000-7ff470000000 ---p 00000000 00:00 0 
7ff470000000-7ff470021000 rw-p 00000000 00:00 0 
7ff470021000-7ff474000000 ---p 00000000 00:00 0 
7ff474000000-7ff474021000 rw-p 00000000 00:00 0 
7ff474021000-7ff478000000 ---p 00000000 00:00 0 
7ff478000000-7ff478038000 rw-p 00000000 00:00 0 
7ff478038000-7ff47c000000 ---p 00000000 00:00 0 
7ff47c000000-7ff47c0cc000 rw-p 00000000 00:00 0 
7ff47c0cc000-7ff480000000 ---p 00000000 00:00 0 
7ff480000000-7ff480021000 rw-p 00000000 00:00 0 
7ff480021000-7ff484000000 ---p 00000000 00:00 0 
7ff484000000-7ff484025000 rw-p 00000000 00:00 0 
7ff484025000-7ff488000000 ---p 00000000 00:00 0 
7ff488000000-7ff488026000 rw-p 00000000 00:00 0 
7ff488026000-7ff48c000000 ---p 00000000 00:00 0 
7ff48c000000-7ff48c021000 rw-p 00000000 00:00 0 
7ff48c021000-7ff490000000 ---p 00000000 00:00 0 
7ff490000000-7ff490126000 rw-p 00000000 00:00 0 
7ff490126000-7ff494000000 ---p 00000000 00:00 0 
7ff494000000-7ff494055000 rw-p 00000000 00:00 0 
7ff494055000-7ff498000000 ---p 00000000 00:00 0 
7ff498000000-7ff498021000 rw-p 00000000 00:00 0 
7ff498021000-7ff49c000000 ---p 00000000 00:00 0 
7ff49c000000-7ff49c9c6000 rw-p 00000000 00:00 0 
7ff49c9c6000-7ff4a0000000 ---p 00000000 00:00 0 
7ff4a0000000-7ff4a0021000 rw-p 00000000 00:00 0 
7ff4a0021000-7ff4a4000000 ---p 00000000 00:00 0 
7ff4a4000000-7ff4a4021000 rw-p 00000000 00:00 0 
7ff4a4021000-7ff4a8000000 ---p 00000000 00:00 0 
7ff4a8000000-7ff4a8021000 rw-p 00000000 00:00 0 
7ff4a8021000-7ff4ac000000 ---p 00000000 00:00 0 
7ff4ac000000-7ff4ac021000 rw-p 00000000 00:00 0 
7ff4ac021000-7ff4b0000000 ---p 00000000 00:00 0 
7ff4b0000000-7ff4b0021000 rw-p 00000000 00:00 0 
7ff4b0021000-7ff4b4000000 ---p 00000000 00:00 0 
7ff4b4000000-7ff4b4118000 rw-p 00000000 00:00 0 
7ff4b4118000-7ff4b8000000 ---p 00000000 00:00 0 
7ff4b8000000-7ff4b813d000 rw-p 00000000 00:00 0 
7ff4b813d000-7ff4bc000000 ---p 00000000 00:00 0 
7ff4bc000000-7ff4bc2aa000 rw-p 00000000 00:00 0 
7ff4bc2aa000-7ff4c0000000 ---p 00000000 00:00 0 
7ff4c0000000-7ff4c0097000 rw-p 00000000 00:00 0 
7ff4c0097000-7ff4c4000000 ---p 00000000 00:00 0 
7ff4c4000000-7ff4c69a9000 rw-p 00000000 00:00 0 
7ff4c69a9000-7ff4c8000000 ---p 00000000 00:00 0 
7ff4c8000000-7ff4ca971000 rw-p 00000000 00:00 0 
7ff4ca971000-7ff4cc000000 ---p 00000000 00:00 0 
7ff4cc000000-7ff4cff6d000 rw-p 00000000 00:00 0 
7ff4cff6d000-7ff4d0000000 ---p 00000000 00:00 0 
7ff4d0000000-7ff4d009b000 rw-p 00000000 00:00 0 
7ff4d009b000-7ff4d4000000 ---p 00000000 00:00 0 
7ff4d4000000-7ff4d7f52000 rw-p 00000000 00:00 0 
7ff4d7f52000-7ff4d8000000 ---p 00000000 00:00 0 
7ff4d804d000-7ff4da16e000 rwxp 00000000 00:00 0 
7ff4da16e000-7ff4e0000000 r--p 00000000 fd:00 1839327                    /usr/lib/locale/locale-archive
7ff4e0000000-7ff4e005f000 rw-p 00000000 00:00 0 
7ff4e005f000-7ff4e4000000 ---p 00000000 00:00 0 
7ff4e4000000-7ff4e7e6b000 rw-p 00000000 00:00 0 
7ff4e7e6b000-7ff4e8000000 ---p 00000000 00:00 0 
7ff4e8000000-7ff4ebe93000 rw-p 00000000 00:00 0 
7ff4ebe93000-7ff4ec000000 ---p 00000000 00:00 0 
7ff4ec000000-7ff4efed0000 rw-p 00000000 00:00 0 
7ff4efed0000-7ff4f0000000 ---p 00000000 00:00 0 
7ff4f0000000-7ff4f3ff9000 rw-p 00000000 00:00 0 
7ff4f3ff9000-7ff4f4000000 ---p 00000000 00:00 0 
7ff4f4000000-7ff4f7ff9000 rw-p 00000000 00:00 0 
7ff4f7ff9000-7ff4f8000000 ---p 00000000 00:00 0 
7ff4f8000000-7ff4f8179000 rw-p 00000000 00:00 0 
7ff4f8179000-7ff4fc000000 ---p 00000000 00:00 0 
7ff4fc023000-7ff4fd437000 rwxp 00000000 00:00 0 
7ff4fd437000-7ff4fd43d000 r-xp 00000000 fd:00 1849645                    /usr/java/jdk1.7.0_80/jre/lib/amd64/headless/libmawt.so
7ff4fd43d000-7ff4fd63d000 ---p 00006000 fd:00 1849645                    /usr/java/jdk1.7.0_80/jre/lib/amd64/headless/libmawt.so
7ff4fd63d000-7ff4fd63e000 rw-p 00006000 fd:00 1849645                    /usr/java/jdk1.7.0_80/jre/lib/amd64/headless/libmawt.so
7ff4fd63e000-7ff4fd6e0000 r-xp 00000000 fd:00 1849651                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libawt.so
7ff4fd6e0000-7ff4fd8e0000 ---p 000a2000 fd:00 1849651                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libawt.so
7ff4fd8e0000-7ff4fd8ec000 rw-p 000a2000 fd:00 1849651                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libawt.so
7ff4fd8ec000-7ff4fd910000 rw-p 00000000 00:00 0 
7ff4fd910000-7ff4fdd14000 rwxp 00000000 00:00 0 
7ff4fdd14000-7ff4fdd19000 r-xp 00000000 fd:00 2228253                    /lib64/libnss_dns-2.12.so
7ff4fdd19000-7ff4fdf18000 ---p 00005000 fd:00 2228253                    /lib64/libnss_dns-2.12.so
7ff4fdf18000-7ff4fdf19000 r--p 00004000 fd:00 2228253                    /lib64/libnss_dns-2.12.so
7ff4fdf19000-7ff4fdf1a000 rw-p 00005000 fd:00 2228253                    /lib64/libnss_dns-2.12.so
7ff4fdf1a000-7ff4fe621000 rwxp 00000000 00:00 0 
7ff4fe621000-7ff4fe622000 ---p 00000000 00:00 0 
7ff4fe622000-7ff4fe823000 rwxp 00000000 00:00 0 
7ff4fe823000-7ff4fe855000 r-xp 00000000 fd:00 1849691                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libsunec.so
7ff4fe855000-7ff4fea54000 ---p 00032000 fd:00 1849691                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libsunec.so
7ff4fea54000-7ff4fea5a000 rw-p 00031000 fd:00 1849691                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libsunec.so
7ff4fea5a000-7ff4fea6a000 rw-p 00000000 00:00 0 
7ff4fea6a000-7ff4fee6e000 rwxp 00000000 00:00 0 
7ff4fee6e000-7ff4fee6f000 ---p 00000000 00:00 0 
7ff4fee6f000-7ff4fef6f000 rwxp 00000000 00:00 0 
7ff4fef6f000-7ff4fef70000 ---p 00000000 00:00 0 
7ff4fef70000-7ff4ff272000 rwxp 00000000 00:00 0 
7ff4ff28a000-7ff4ff28d000 r--s 0002d000 fd:00 2104954                    /usr/java/jdk1.7.0_80/jre/lib/ext/sunjce_provider.jar
7ff4ff28d000-7ff4ff298000 r--s 0037c000 fd:00 1849767                    /usr/java/jdk1.7.0_80/jre/lib/charsets.jar
7ff4ff298000-7ff4ff2a0000 r-xp 00000000 fd:00 1849681                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libmanagement.so
7ff4ff2a0000-7ff4ff49f000 ---p 00008000 fd:00 1849681                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libmanagement.so
7ff4ff49f000-7ff4ff4a0000 rw-p 00007000 fd:00 1849681                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libmanagement.so
7ff4ff4a0000-7ff4ff4ac000 r--s 000af000 fd:00 1849781                    /usr/java/jdk1.7.0_80/jre/lib/resources.jar
7ff4ff4ad000-7ff4ff4ae000 rw-p 00000000 00:00 0 
7ff4ff4ae000-7ff4ff4af000 r--s 00000000 fd:00 2107394                    /tmp/inspect134837734637873680.jar
7ff4ff4af000-7ff4ff4b0000 r--s 00001000 fd:00 2107397                    /tmp/inspect4658776253430949836.jar
7ff4ff4b0000-7ff4ff4b2000 r--s 00001000 fd:00 2107390                    /tmp/tingyun-agent-java-bootstrap4001032793632473300.jar
7ff4ff4b2000-7ff4ff4b3000 r--s 00000000 fd:00 2107393                    /tmp/inspect3261882202895610258.jar
7ff4ff4b3000-7ff4ff4b4000 r--s 00000000 fd:00 2107392                    /tmp/inspect8008223314867082125.jar
7ff4ff4b4000-7ff4ff4c4000 r-xp 00000000 fd:00 1849684                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libnio.so
7ff4ff4c4000-7ff4ff6c4000 ---p 00010000 fd:00 1849684                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libnio.so
7ff4ff6c4000-7ff4ff6c5000 rw-p 00010000 fd:00 1849684                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libnio.so
7ff4ff6c5000-7ff4ff6cc000 r--s 00000000 fd:00 1840259                    /usr/lib64/gconv/gconv-modules.cache
7ff4ff6cc000-7ff4ff6e0000 r--p 00000000 fd:00 2099775                    /usr/share/locale/zh_CN/LC_MESSAGES/libc.mo
7ff4ff6e0000-7ff4ff9e0000 rw-p 00000000 00:00 0 
7ff4ff9e0000-7ff4ff9f7000 r-xp 00000000 fd:00 1849683                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libnet.so
7ff4ff9f7000-7ff4ffbf6000 ---p 00017000 fd:00 1849683                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libnet.so
7ff4ffbf6000-7ff4ffbf7000 rw-p 00016000 fd:00 1849683                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libnet.so
7ff4ffbf7000-7ff4ffbf8000 r--s 00001000 fd:00 2107389                    /tmp/tingyun-agent-inspect-api4939041544174027429.jar
7ff4ffbf9000-7ff4ffbfc000 r--s 0000b000 fd:00 2107355                    /tmp/tingyun-agent-api9053347362460266180.jar
7ff4ffbfc000-7ff4ffbff000 r--s 00037000 fd:00 2104955                    /usr/java/jdk1.7.0_80/jre/lib/ext/sunpkcs11.jar
7ff4ffbff000-7ff4ffc03000 r--s 00018000 fd:00 2107354                    /tmp/tingyun-agent-proxy6817090345077251008.jar
7ff4ffc03000-7ff4ffc04000 r--s 00003000 fd:00 2104953                    /usr/java/jdk1.7.0_80/jre/lib/ext/sunec.jar
7ff4ffc04000-7ff4ffc07000 r--s 00019000 fd:00 1849763                    /usr/java/jdk1.7.0_80/jre/lib/jce.jar
7ff4ffc07000-7ff4ffc0b000 r--s 0008b000 fd:00 1849782                    /usr/java/jdk1.7.0_80/jre/lib/jsse.jar
7ff4ffc0b000-7ff4ffc94000 r--s 00647000 fd:00 3155223                    /opt/csc-center-bill/tingyun/tingyun-agent-java.jar
7ff4ffc94000-7ff4ffca2000 r--s 000aa000 fd:00 1731031                    /opt/csc-center-bill/lib/commons-imaging-1.0.0.jar
7ff4ffca2000-7ff4ffcab000 r--s 00066000 fd:00 1731023                    /opt/csc-center-bill/lib/aviator-2.3.2.jar
7ff4ffcab000-7ff4ffcb6000 r--s 00085000 fd:00 1731093                    /opt/csc-center-bill/lib/mongo-java-driver-2.12.1.jar
7ff4ffcb6000-7ff4ffcc2000 r--s 00073000 fd:00 1731121                    /opt/csc-center-bill/lib/spring-data-mongodb-1.5.4.RELEASE.jar
7ff4ffcc2000-7ff4ffcc7000 r--s 00045000 fd:00 1731102                    /opt/csc-center-bill/lib/opencv-300-2.0.0.Final.RELEASE.jar
7ff4ffcc7000-7ff4ffcc8000 r--s 00006000 fd:00 1731103                    /opt/csc-center-bill/lib/opencv-util-2.3.0.RELEASE.jar
7ff4ffcc8000-7ff4ffcc9000 r--s 00006000 fd:00 1731101                    /opt/csc-center-bill/lib/noggit-0.6.jar
7ff4ffcc9000-7ff4ffccf000 r--s 00071000 fd:00 1731135                    /opt/csc-center-bill/lib/woodstox-core-asl-4.4.1.jar
7ff4ffccf000-7ff4ffcd3000 r--s 00024000 fd:00 1731131                    /opt/csc-center-bill/lib/stax2-api-3.1.4.jar
7ff4ffcd3000-7ff4ffcd4000 r--s 00009000 fd:00 1731072                    /opt/csc-center-bill/lib/httpmime-4.4.1.jar
7ff4ffcd4000-7ff4ffce1000 r--s 00099000 fd:00 1731112                    /opt/csc-center-bill/lib/solr-solrj-5.4.1.jar
7ff4ffce1000-7ff4ffce2000 r--s 00000000 fd:00 1731055                    /opt/csc-center-bill/lib/encoding-1.0.1.jar
7ff4ffce2000-7ff4ffcfa000 r--s 00110000 fd:00 1731099                    /opt/csc-center-bill/lib/netty-3.7.0.Final.jar
7ff4ffcfa000-7ff4ffcfc000 r--s 00014000 fd:00 1731087                    /opt/csc-center-bill/lib/jline-0.9.94.jar
7ff4ffcfc000-7ff4ffd08000 r--s 000b6000 fd:00 1731144                    /opt/csc-center-bill/lib/zookeeper-3.4.6.jar
7ff4ffd08000-7ff4ffd0a000 r--s 0000e000 fd:00 1731143                    /opt/csc-center-bill/lib/zkclient-0.1.jar
7ff4ffd0a000-7ff4ffd1a000 r--s 000b2000 fd:00 1731098                    /opt/csc-center-bill/lib/netty-3.2.5.Final.jar
7ff4ffd1a000-7ff4ffd35000 r--s 00132000 fd:00 1731053                    /opt/csc-center-bill/lib/dubbo-2.5.3.jar
7ff4ffd35000-7ff4ffd40000 r--s 0008a000 fd:00 1731024                    /opt/csc-center-bill/lib/c3p0-0.9.1.1.jar
7ff4ffd40000-7ff4ffd41000 r--s 00003000 fd:00 1731090                    /opt/csc-center-bill/lib/jta-1.1.jar
7ff4ffd41000-7ff4ffd49000 r--s 0007a000 fd:00 1731105                    /opt/csc-center-bill/lib/quartz-2.0.2.jar
7ff4ffd49000-7ff4ffd50000 r--s 00053000 fd:00 1731092                    /opt/csc-center-bill/lib/log4j-1.2.14.jar
7ff4ffd50000-7ff4ffd53000 r--s 00023000 fd:00 1731085                    /opt/csc-center-bill/lib/jdom-1.1.jar
7ff4ffd53000-7ff4ffd5a000 r--s 0003a000 fd:00 1731027                    /opt/csc-center-bill/lib/commons-codec-1.9.jar
7ff4ffd5a000-7ff4ffd67000 r--s 000a4000 fd:00 1731070                    /opt/csc-center-bill/lib/httpclient-4.4.1.jar
7ff4ffd67000-7ff4ffd6e000 r--s 00048000 fd:00 1731071                    /opt/csc-center-bill/lib/httpcore-4.4.1.jar
7ff4ffd6e000-7ff4ffd73000 r--s 00032000 fd:00 1731086                    /opt/csc-center-bill/lib/jericho-html-3.3.jar
7ff4ffd73000-7ff4ffd7a000 r--s 000c7000 fd:00 1731096                    /opt/csc-center-bill/lib/mysql-connector-java-5.1.23.jar
7ff4ffd7a000-7ff4ffd9b000 r--s 001dd000 fd:00 1731052                    /opt/csc-center-bill/lib/druid-1.0.18.jar
7ff4ffd9b000-7ff4ffd9e000 r--s 00015000 fd:00 1731038                    /opt/csc-center-bill/lib/commons-pool-1.5.4.jar
7ff4ffd9e000-7ff4ffda1000 r--s 00025000 fd:00 1731029                    /opt/csc-center-bill/lib/commons-dbcp-1.4.jar
7ff4ffda1000-7ff4ffda2000 r--s 00002000 fd:00 1731081                    /opt/csc-center-bill/lib/jboss-transaction-api_1.1_spec-1.0.0.Final.jar
7ff4ffda2000-7ff4ffda4000 r--s 0000d000 fd:00 1731079                    /opt/csc-center-bill/lib/jboss-logging-3.1.0.GA.jar
7ff4ffda4000-7ff4ffdae000 r--s 000a5000 fd:00 1731076                    /opt/csc-center-bill/lib/javassist-3.18.0-GA.jar
7ff4ffdae000-7ff4ffdb3000 r--s 00048000 fd:00 1731051                    /opt/csc-center-bill/lib/dom4j-2.0.0.jar
7ff4ffdb3000-7ff4ffdb8000 r--s 00068000 fd:00 1731018                    /opt/csc-center-bill/lib/antlr-2.7.7.jar
7ff4ffdb8000-7ff4ffdba000 r--s 0000e000 fd:00 1731036                    /opt/csc-center-bill/lib/commons-logging-1.1.3.jar
7ff4ffdba000-7ff4ffdde000 r--s 001aa000 fd:00 1731061                    /opt/csc-center-bill/lib/guava-13.0.1.jar
7ff4ffdde000-7ff4ffde3000 r--s 00017000 fd:00 1731068                    /opt/csc-center-bill/lib/hibernate-jpa-2.1-api-1.0.0.Final.jar
7ff4ffde3000-7ff4ffde6000 r--s 00009000 fd:00 1731134                    /opt/csc-center-bill/lib/validation-api-1.0.0.GA.jar
7ff4ffde6000-7ff4ffdf1000 r--s 0006a000 fd:00 1731069                    /opt/csc-center-bill/lib/hibernate-validator-4.3.1.Final.jar
7ff4ffdf1000-7ff4ffe06000 r--s 000e1000 fd:00 1731054                    /opt/csc-center-bill/lib/ehcache-core-2.4.3.jar
7ff4ffe06000-7ff4ffe0a000 r--s 0001e000 fd:00 1731065                    /opt/csc-center-bill/lib/hibernate-ehcache-4.3.8.Final.jar
7ff4ffe0a000-7ff4ffe18000 r--s 00091000 fd:00 1731066                    /opt/csc-center-bill/lib/hibernate-entitymanager-4.3.8.Final.jar
7ff4ffe18000-7ff4ffe1a000 r--s 00011000 fd:00 1731075                    /opt/csc-center-bill/lib/jandex-1.1.0.Final.jar
7ff4ffe1a000-7ff4ffe1d000 r--s 00010000 fd:00 1731063                    /opt/csc-center-bill/lib/hibernate-commons-annotations-4.0.5.Final.jar
7ff4ffe1d000-7ff4ffe1e000 r--s 00006000 fd:00 1731082                    /opt/csc-center-bill/lib/jboss-transaction-api_1.2_spec-1.0.0.Final.jar
7ff4ffe1e000-7ff4ffe1f000 r--s 00002000 fd:00 1731080                    /opt/csc-center-bill/lib/jboss-logging-annotations-1.2.0.Beta1.jar
7ff4ffe1f000-7ff4ffe7d000 r--s 004aa000 fd:00 1731064                    /opt/csc-center-bill/lib/hibernate-core-4.3.8.Final.jar
7ff4ffe7d000-7ff4ffe7f000 r--s 00003000 fd:00 1731083                    /opt/csc-center-bill/lib/jcl-over-slf4j-1.7.12.jar
7ff4ffe7f000-7ff4ffe83000 r--s 00019000 fd:00 1731021                    /opt/csc-center-bill/lib/aspectjrt-1.8.6.jar
7ff4ffe83000-7ff4ffe90000 r--s 0006f000 fd:00 1731119                    /opt/csc-center-bill/lib/spring-data-commons-1.9.4.RELEASE.jar
7ff4ffe90000-7ff4ffe96000 r--s 00032000 fd:00 1731120                    /opt/csc-center-bill/lib/spring-data-jpa-1.7.4.RELEASE.jar
7ff4ffe96000-7ff4ffe98000 r--s 00008000 fd:00 1731126                    /opt/csc-center-bill/lib/springside-extension-4.1.0.GA.jar
7ff4ffe98000-7ff4ffe9b000 r--s 0000b000 fd:00 1731125                    /opt/csc-center-bill/lib/springside-core-4.1.0.GA.jar
7ff4ffe9b000-7ff4ffe9d000 r--s 00009000 fd:00 1731095                    /opt/csc-center-bill/lib/mybatis-spring-1.1.1.jar
7ff4ffe9d000-7ff4ffeaa000 r--s 00093000 fd:00 1731094                    /opt/csc-center-bill/lib/mybatis-3.1.1.jar
7ff4ffeaa000-7ff4ffeac000 r--s 00001000 fd:00 1731111                    /opt/csc-center-bill/lib/slf4j-log4j12-1.7.5.jar
7ff4ffeac000-7ff4ffeae000 r--s 00005000 fd:00 1731110                    /opt/csc-center-bill/lib/slf4j-api-1.7.5.jar
7ff4ffeae000-7ff4ffeb2000 r--s 00035000 fd:00 1731073                    /opt/csc-center-bill/lib/jackson-core-asl-1.9.12.jar
7ff4ffeb2000-7ff4ffec1000 r--s 000b0000 fd:00 1731074                    /opt/csc-center-bill/lib/jackson-mapper-asl-1.9.12.jar
7ff4ffec1000-7ff4ffec5000 r--s 0002a000 fd:00 1731032                    /opt/csc-center-bill/lib/commons-io-2.4.jar
7ff4ffec5000-7ff4ffecc000 r--s 0005e000 fd:00 1731035                    /opt/csc-center-bill/lib/commons-lang3-3.3.2.jar
7ff4ffecc000-7ff4ffee3000 r--s 0019e000 fd:00 1731022                    /opt/csc-center-bill/lib/aspectjweaver-1.7.0.jar
7ff4ffee3000-7ff4ffee6000 r--s 00011000 fd:00 1731030                    /opt/csc-center-bill/lib/commons-discovery-0.5.jar
7ff4ffee6000-7ff4ffeed000 r--s 00037000 fd:00 1731128                    /opt/csc-center-bill/lib/spring-tx-4.1.4.RELEASE.jar
7ff4ffeed000-7ff4ffef7000 r--s 0005f000 fd:00 1731123                    /opt/csc-center-bill/lib/spring-jdbc-4.1.4.RELEASE.jar
7ff4ffef7000-7ff4ffeff000 r--s 00054000 fd:00 1731124                    /opt/csc-center-bill/lib/spring-orm-4.1.4.RELEASE.jar
7ff4ffeff000-7ff4fff01000 r--s 0000c000 fd:00 1731114                    /opt/csc-center-bill/lib/spring-aspects-4.1.4.RELEASE.jar
7ff4fff01000-7ff4fff06000 r--s 0003b000 fd:00 1731122                    /opt/csc-center-bill/lib/spring-expression-4.1.4.RELEASE.jar
7ff4fff06000-7ff4fff0b000 r--s 00027000 fd:00 1731117                    /opt/csc-center-bill/lib/spring-context-support-4.1.4.RELEASE.jar
7ff4fff0b000-7ff4fff1a000 r--s 000b0000 fd:00 1731130                    /opt/csc-center-bill/lib/spring-webmvc-4.1.4.RELEASE.jar
7ff4fff1a000-7ff4fff1c000 r--s 00000000 fd:00 1731019                    /opt/csc-center-bill/lib/aopalliance-1.0.jar
7ff4fff1c000-7ff4fff25000 r--s 0004f000 fd:00 1731113                    /opt/csc-center-bill/lib/spring-aop-4.1.4.RELEASE.jar
7ff4fff25000-7ff4fff35000 r--s 0009f000 fd:00 1731129                    /opt/csc-center-bill/lib/spring-web-4.1.4.RELEASE.jar
7ff4fff35000-7ff4fff41000 r--s 0006f000 fd:00 1731127                    /opt/csc-center-bill/lib/spring-test-4.1.4.RELEASE.jar
7ff4fff41000-7ff4fff4e000 r--s 000a0000 fd:00 1731115                    /opt/csc-center-bill/lib/spring-beans-4.1.4.RELEASE.jar
7ff4fff4e000-7ff4fff62000 r--s 000e2000 fd:00 1731118                    /opt/csc-center-bill/lib/spring-core-4.1.4.RELEASE.jar
7ff4fff62000-7ff4fff7a000 r--s 000e3000 fd:00 1731116                    /opt/csc-center-bill/lib/spring-context-4.1.4.RELEASE.jar
7ff4fff7a000-7ff4fff7d000 r--s 00013000 fd:00 1731056                    /opt/csc-center-bill/lib/ezmorph-1.0.4.jar
7ff4fff7d000-7ff4fff81000 r--s 0003c000 fd:00 1731033                    /opt/csc-center-bill/lib/commons-lang-2.4.jar
7ff4fff81000-7ff4fff8e000 r--s 0007f000 fd:00 1731028                    /opt/csc-center-bill/lib/commons-collections-3.2.jar
7ff4fff8e000-7ff4fff93000 r--s 0002a000 fd:00 1731026                    /opt/csc-center-bill/lib/commons-beanutils-1.7.0.jar
7ff4fff93000-7ff4fff97000 r--s 00020000 fd:00 1731088                    /opt/csc-center-bill/lib/json-lib-2.2.2-jdk15.jar
7ff4fff97000-7ff4fff98000 r--s 00000000 fd:00 1731077                    /opt/csc-center-bill/lib/javax.inject-1.jar
7ff4fff98000-7ff4fff9c000 r--s 00017000 fd:00 1731132                    /opt/csc-center-bill/lib/thumbnailator-0.4.8.jar
7ff4fff9c000-7ff4fffa2000 r--s 00043000 fd:00 1731089                    /opt/csc-center-bill/lib/jsoup-1.7.3.jar
7ff4fffa2000-7ff4fffa4000 r--s 00014000 fd:00 1731057                    /opt/csc-center-bill/lib/fastdfs_client-1.20.jar
7ff4fffa4000-7ff4fffa9000 r--s 00056000 fd:00 1731058                    /opt/csc-center-bill/lib/fastjson-1.2.10.jar
7ff4fffa9000-7ff4fffaf000 r--s 00042000 fd:00 1731037                    /opt/csc-center-bill/lib/commons-net-3.4.jar
7ff4fffaf000-7ff4fffce000 r--s 001ae000 fd:00 1731100                    /opt/csc-center-bill/lib/netty-all-4.0.25.Final.jar
7ff4fffce000-7ff4fffd1000 r--s 00012000 fd:00 1731108                    /opt/csc-center-bill/lib/rocketmq-remoting-3.2.6.jar
7ff4fffd1000-7ff4fffd8000 r--s 0002c000 fd:00 1731107                    /opt/csc-center-bill/lib/rocketmq-common-3.2.6.jar
7ff4fffd8000-7ff4fffdd000 r--s 00037000 fd:00 1731106                    /opt/csc-center-bill/lib/rocketmq-client-3.2.6.jar
7ff4fffdd000-7ff4fffe2000 r--s 00039000 fd:00 1731047                    /opt/csc-center-bill/lib/cxf-rt-transports-http-2.7.12.jar
7ff4fffe2000-7ff4fffe4000 r--s 00010000 fd:00 1731097                    /opt/csc-center-bill/lib/neethi-3.0.3.jar
7ff4fffe4000-7ff4fffe9000 r--s 00030000 fd:00 1731049                    /opt/csc-center-bill/lib/cxf-rt-ws-policy-2.7.12.jar
7ff4fffe9000-7ff4fffff000 r--s 000fa000 fd:00 1731078                    /opt/csc-center-bill/lib/jaxb-impl-2.2.6.jar
7ff4fffff000-7ff508000000 rw-p 00000000 00:00 0 
7ff508000000-7ff508101000 rw-p 00000000 00:00 0 
7ff508101000-7ff50c000000 ---p 00000000 00:00 0 
7ff50c000000-7ff50fd91000 rw-p 00000000 00:00 0 
7ff50fd91000-7ff510000000 ---p 00000000 00:00 0 
7ff510000000-7ff513fc3000 rw-p 00000000 00:00 0 
7ff513fc3000-7ff514000000 ---p 00000000 00:00 0 
7ff514000000-7ff517eb4000 rw-p 00000000 00:00 0 
7ff517eb4000-7ff518000000 ---p 00000000 00:00 0 
7ff518000000-7ff51bff7000 rw-p 00000000 00:00 0 
7ff51bff7000-7ff51c000000 ---p 00000000 00:00 0 
7ff51c000000-7ff51faac000 rw-p 00000000 00:00 0 
7ff51faac000-7ff520000000 ---p 00000000 00:00 0 
7ff520000000-7ff523ff3000 rw-p 00000000 00:00 0 
7ff523ff3000-7ff524000000 ---p 00000000 00:00 0 
7ff524000000-7ff524004000 r--s 000f7000 fd:00 2105063                    /usr/java/jdk1.7.0_80/jre/lib/ext/localedata.jar
7ff524004000-7ff524006000 r--s 00012000 fd:00 1731048                    /opt/csc-center-bill/lib/cxf-rt-ws-addr-2.7.12.jar
7ff524006000-7ff524008000 r--s 0000f000 fd:00 1731046                    /opt/csc-center-bill/lib/cxf-rt-frontend-simple-2.7.12.jar
7ff524008000-7ff52400a000 r--s 00008000 fd:00 1731042                    /opt/csc-center-bill/lib/cxf-rt-bindings-xml-2.7.12.jar
7ff52400a000-7ff524011000 r--s 0005e000 fd:00 1731043                    /opt/csc-center-bill/lib/cxf-rt-core-2.7.12.jar
7ff524011000-7ff524015000 r--s 0002a000 fd:00 1731136                    /opt/csc-center-bill/lib/wsdl4j-1.6.3.jar
7ff524015000-7ff52401a000 r--s 00032000 fd:00 1731059                    /opt/csc-center-bill/lib/geronimo-javamail_1.4_spec-1.7.1.jar
7ff52401a000-7ff52401f000 r--s 00024000 fd:00 1731140                    /opt/csc-center-bill/lib/xmlschema-core-2.1.0.jar
7ff52401f000-7ff524033000 r--s 000fa000 fd:00 1731040                    /opt/csc-center-bill/lib/cxf-api-2.7.12.jar
7ff524033000-7ff52404e000 r--s 000fb000 fd:00 1729063                    /opt/csc-center-bill/csc-center-bill.jar
7ff52404e000-7ff524452000 rwxp 00000000 00:00 0 
7ff524452000-7ff524453000 ---p 00000000 00:00 0 
7ff524453000-7ff524553000 rwxp 00000000 00:00 0 
7ff524553000-7ff52459e000 rw-p 00000000 00:00 0 
7ff52459e000-7ff52475e000 r--s 039fb000 fd:00 1849807                    /usr/java/jdk1.7.0_80/jre/lib/rt.jar
7ff52475e000-7ff524968000 rw-p 00000000 00:00 0 
7ff524968000-7ff524969000 ---p 00000000 00:00 0 
7ff524969000-7ff524a69000 rwxp 00000000 00:00 0 
7ff524a69000-7ff525271000 rw-p 00000000 00:00 0 
7ff525271000-7ff525272000 ---p 00000000 00:00 0 
7ff525272000-7ff525372000 rwxp 00000000 00:00 0 
7ff525372000-7ff525373000 ---p 00000000 00:00 0 
7ff525373000-7ff525473000 rwxp 00000000 00:00 0 
7ff525473000-7ff525e75000 rw-p 00000000 00:00 0 
7ff525e75000-7ff525ef5000 rw-p 00000000 00:00 0 
7ff525ef5000-7ff5266da000 rw-p 00000000 00:00 0 
7ff5266da000-7ff5269f6000 rw-p 00000000 00:00 0 
7ff5269f6000-7ff527ae3000 rw-p 00000000 00:00 0 
7ff527ae3000-7ff527dfe000 rw-p 00000000 00:00 0 
7ff527dfe000-7ff527e7e000 rw-p 00000000 00:00 0 
7ff527e7e000-7ff527efe000 rw-p 00000000 00:00 0 
7ff527efe000-7ff527eff000 rw-p 00000000 00:00 0 
7ff527eff000-7ff527f00000 ---p 00000000 00:00 0 
7ff527f00000-7ff528000000 rwxp 00000000 00:00 0 
7ff528000000-7ff52bff8000 rw-p 00000000 00:00 0 
7ff52bff8000-7ff52c000000 ---p 00000000 00:00 0 
7ff52c000000-7ff52c005000 r--s 0002e000 fd:00 1731041                    /opt/csc-center-bill/lib/cxf-rt-bindings-soap-2.7.12.jar
7ff52c005000-7ff52c09e000 rw-p 00000000 00:00 0 
7ff52c09e000-7ff52c09f000 ---p 00000000 00:00 0 
7ff52c09f000-7ff52c19f000 rwxp 00000000 00:00 0 
7ff52c19f000-7ff52c1a0000 ---p 00000000 00:00 0 
7ff52c1a0000-7ff52c2a0000 rwxp 00000000 00:00 0 
7ff52c2a0000-7ff52c2a1000 ---p 00000000 00:00 0 
7ff52c2a1000-7ff52c3a1000 rwxp 00000000 00:00 0 
7ff52c3a1000-7ff52c3a2000 ---p 00000000 00:00 0 
7ff52c3a2000-7ff52c4a2000 rwxp 00000000 00:00 0 
7ff52c4a2000-7ff52c4a3000 ---p 00000000 00:00 0 
7ff52c4a3000-7ff52c5a3000 rwxp 00000000 00:00 0 
7ff52c5a3000-7ff52c5a4000 ---p 00000000 00:00 0 
7ff52c5a4000-7ff52c6a4000 rwxp 00000000 00:00 0 
7ff52c6a4000-7ff52c6a5000 ---p 00000000 00:00 0 
7ff52c6a5000-7ff52dff5000 rwxp 00000000 00:00 0 
7ff52dff5000-7ff52f7a5000 rw-p 00000000 00:00 0 
7ff52f7a5000-7ff52f7bc000 r-xp 00000000 fd:00 1849695                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libzip.so
7ff52f7bc000-7ff52f9bc000 ---p 00017000 fd:00 1849695                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libzip.so
7ff52f9bc000-7ff52f9bd000 rw-p 00017000 fd:00 1849695                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libzip.so
7ff52f9bd000-7ff52f9ca000 r-xp 00000000 fd:00 2228255                    /lib64/libnss_files-2.12.so
7ff52f9ca000-7ff52fbc9000 ---p 0000d000 fd:00 2228255                    /lib64/libnss_files-2.12.so
7ff52fbc9000-7ff52fbca000 r--p 0000c000 fd:00 2228255                    /lib64/libnss_files-2.12.so
7ff52fbca000-7ff52fbcb000 rw-p 0000d000 fd:00 2228255                    /lib64/libnss_files-2.12.so
7ff52fbcb000-7ff52fbd5000 r-xp 00000000 fd:00 1849660                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libinstrument.so
7ff52fbd5000-7ff52fdd4000 ---p 0000a000 fd:00 1849660                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libinstrument.so
7ff52fdd4000-7ff52fdd5000 rw-p 00009000 fd:00 1849660                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libinstrument.so
7ff52fdd5000-7ff52fdfe000 r-xp 00000000 fd:00 1849665                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libjava.so
7ff52fdfe000-7ff52fffe000 ---p 00029000 fd:00 1849665                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libjava.so
7ff52fffe000-7ff530000000 rw-p 00029000 fd:00 1849665                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libjava.so
7ff530000000-7ff533fb9000 rw-p 00000000 00:00 0 
7ff533fb9000-7ff534000000 ---p 00000000 00:00 0 
7ff534000000-7ff534001000 r--s 00003000 fd:00 1731060                    /opt/csc-center-bill/lib/geronimo-ws-metadata_2.0_spec-1.1.3.jar
7ff534001000-7ff534003000 r--s 0001e000 fd:00 1731044                    /opt/csc-center-bill/lib/cxf-rt-databinding-jaxb-2.7.12.jar
7ff534003000-7ff534005000 r--s 00013000 fd:00 1731139                    /opt/csc-center-bill/lib/xml-resolver-1.2.jar
7ff534005000-7ff53400b000 r--s 0005a000 fd:00 1731045                    /opt/csc-center-bill/lib/cxf-rt-frontend-jaxws-2.7.12.jar
7ff53400b000-7ff53400d000 r--s 00005000 fd:00 1731141                    /opt/csc-center-bill/lib/xpp3_min-1.1.4c.jar
7ff53400d000-7ff53401a000 r--s 00075000 fd:00 1731142                    /opt/csc-center-bill/lib/xstream-1.4.7.jar
7ff53401a000-7ff5340e2000 rw-p 00000000 00:00 0 
7ff5340e2000-7ff534140000 rw-p 00000000 00:00 0 
7ff534140000-7ff53414d000 r-xp 00000000 fd:00 1849694                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libverify.so
7ff53414d000-7ff53434c000 ---p 0000d000 fd:00 1849694                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libverify.so
7ff53434c000-7ff53434e000 rw-p 0000c000 fd:00 1849694                    /usr/java/jdk1.7.0_80/jre/lib/amd64/libverify.so
7ff53434e000-7ff53434f000 ---p 00000000 00:00 0 
7ff53434f000-7ff53444f000 rwxp 00000000 00:00 0 
7ff53444f000-7ff534fc5000 r-xp 00000000 fd:00 1849699                    /usr/java/jdk1.7.0_80/jre/lib/amd64/server/libjvm.so
7ff534fc5000-7ff5351c4000 ---p 00b76000 fd:00 1849699                    /usr/java/jdk1.7.0_80/jre/lib/amd64/server/libjvm.so
7ff5351c4000-7ff535288000 rw-p 00b75000 fd:00 1849699                    /usr/java/jdk1.7.0_80/jre/lib/amd64/server/libjvm.so
7ff535288000-7ff5352cc000 rw-p 00000000 00:00 0 
7ff5352cc000-7ff5352e1000 r-xp 00000000 fd:00 1849647                    /usr/java/jdk1.7.0_80/jre/lib/amd64/jli/libjli.so
7ff5352e1000-7ff5354e0000 ---p 00015000 fd:00 1849647                    /usr/java/jdk1.7.0_80/jre/lib/amd64/jli/libjli.so
7ff5354e0000-7ff5354e1000 rw-p 00014000 fd:00 1849647                    /usr/java/jdk1.7.0_80/jre/lib/amd64/jli/libjli.so
7ff5354e1000-7ff5354e2000 rw-p 00000000 00:00 0 
7ff5354e2000-7ff5354e3000 r--s 0000a000 fd:00 1731020                    /opt/csc-center-bill/lib/asm-3.3.1.jar
7ff5354e3000-7ff5354e4000 r--s 00001000 fd:00 1731138                    /opt/csc-center-bill/lib/xmlpull-1.1.3.1.jar
7ff5354e4000-7ff5354ec000 rw-s 00000000 fd:00 2629917                    /tmp/hsperfdata_csc/16261
7ff5354ec000-7ff5354ed000 rw-p 00000000 00:00 0 
7ff5354ed000-7ff5354ee000 ---p 00000000 00:00 0 
7ff5354ee000-7ff5354ef000 rw-p 00000000 00:00 0 
7ffc3ab32000-7ffc3ab45000 rwxp 00000000 00:00 0                          [stack]
7ffc3ab45000-7ffc3ab47000 rw-p 00000000 00:00 0 
7ffc3ab5c000-7ffc3ab5d000 r-xp 00000000 00:00 0                          [vdso]
ffffffffff600000-ffffffffff601000 r-xp 00000000 00:00 0                  [vsyscall]

VM Arguments:
jvm_args: -Ddefault.client.encoding=UTF-8 -Dfile.encoding=UTF-8 -Duser.language=Zh -Duser.region=CN -Djava.awt.headless=true -Xms1024m -Xmx6144m -Xmn512m -Xss1024k -XX:PermSize=256m -XX:MaxPermSize=512m -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -XX:+CMSParallelRemarkEnabled -XX:SurvivorRatio=8 -XX:MaxTenuringThreshold=1 -XX:CMSInitiatingOccupancyFraction=75 -XX:+UseCMSInitiatingOccupancyOnly -javaagent:/opt/csc-center-bill/tingyun/tingyun-agent-java.jar 
java_command: csc-center-bill.jar
Launcher Type: SUN_STANDARD

Environment Variables:
JAVA_HOME=/usr/java/jdk1.7.0_80
JRE_HOME=/usr/java/jdk1.7.0_80/jre
CLASSPATH=.:/usr/java/jdk1.7.0_80/lib/dt.jar:/usr/java/jdk1.7.0_80/lib/tools.jar
PATH=/usr/java/jdk1.7.0_80/bin:/usr/lib64/qt-3.3/bin:/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/sbin:/home/test/bin
SHELL=/bin/bash

Signal Handlers:
SIGSEGV: [libjvm.so+0x9a3b20], sa_mask[0]=0x7ffbfeff, sa_flags=0x10000004
SIGBUS: [libjvm.so+0x9a3b20], sa_mask[0]=0x7ffbfeff, sa_flags=0x10000004
SIGFPE: [libjvm.so+0x81e740], sa_mask[0]=0x7ffbfeff, sa_flags=0x10000004
SIGPIPE: [libjvm.so+0x81e740], sa_mask[0]=0x7ffbfeff, sa_flags=0x10000004
SIGXFSZ: [libjvm.so+0x81e740], sa_mask[0]=0x7ffbfeff, sa_flags=0x10000004
SIGILL: [libjvm.so+0x81e740], sa_mask[0]=0x7ffbfeff, sa_flags=0x10000004
SIGUSR1: SIG_DFL, sa_mask[0]=0x00000000, sa_flags=0x00000000
SIGUSR2: [libjvm.so+0x81ffb0], sa_mask[0]=0x00000000, sa_flags=0x10000004
SIGHUP: SIG_IGN, sa_mask[0]=0x00000000, sa_flags=0x00000000
SIGINT: SIG_IGN, sa_mask[0]=0x00000000, sa_flags=0x00000000
SIGTERM: [libjvm.so+0x8210d0], sa_mask[0]=0x7ffbfeff, sa_flags=0x10000004
SIGQUIT: [libjvm.so+0x8210d0], sa_mask[0]=0x7ffbfeff, sa_flags=0x10000004


---------------  S Y S T E M  ---------------

OS:CentOS release 6.8 (Final)

uname:Linux 2.6.32-642.4.2.el6.x86_64 #1 SMP Tue Aug 23 19:58:13 UTC 2016 x86_64
libc:glibc 2.12 NPTL 2.12 
rlimit: STACK 10240k, CORE 0k, NPROC 65535, NOFILE 65535, AS infinity
load average:0.31 0.32 0.37

/proc/meminfo:
MemTotal:       32880152 kB
MemFree:         3998716 kB
Buffers:          173760 kB
Cached:          8588760 kB
SwapCached:        23724 kB
Active:         21575056 kB
Inactive:        6428572 kB
Active(anon):   17230396 kB
Inactive(anon):  2011884 kB
Active(file):    4344660 kB
Inactive(file):  4416688 kB
Unevictable:           0 kB
Mlocked:               0 kB
SwapTotal:      16515068 kB
SwapFree:       15621172 kB
Dirty:              4972 kB
Writeback:             0 kB
AnonPages:      19225692 kB
Mapped:            32736 kB
Shmem:               648 kB
Slab:             546996 kB
SReclaimable:     493308 kB
SUnreclaim:        53688 kB
KernelStack:       48864 kB
PageTables:        55892 kB
NFS_Unstable:          0 kB
Bounce:                0 kB
WritebackTmp:          0 kB
CommitLimit:    32955144 kB
Committed_AS:   24721452 kB
VmallocTotal:   34359738367 kB
VmallocUsed:      207784 kB
VmallocChunk:   34359519396 kB
HardwareCorrupted:     0 kB
AnonHugePages:  18456576 kB
HugePages_Total:       0
HugePages_Free:        0
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
DirectMap4k:       10240 kB
DirectMap2M:    33544192 kB


CPU:total 8 (4 cores per cpu, 1 threads per core) family 6 model 47 stepping 2, cmov, cx8, fxsr, mmx, sse, sse2, sse3, ssse3, sse4.1, sse4.2, popcnt, aes, tsc, tscinvbit

/proc/cpuinfo:
processor	: 0
vendor_id	: GenuineIntel
cpu family	: 6
model		: 47
model name	: Intel(R) Xeon(R) CPU E7- 4870  @ 2.40GHz
stepping	: 2
microcode	: 52
cpu MHz		: 2394.000
cache size	: 30720 KB
physical id	: 0
siblings	: 4
core id		: 0
cpu cores	: 4
apicid		: 0
initial apicid	: 0
fpu		: yes
fpu_exception	: yes
cpuid level	: 11
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts mmx fxsr sse sse2 ss ht syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts xtopology tsc_reliable nonstop_tsc aperfmperf unfair_spinlock pni pclmulqdq ssse3 cx16 sse4_1 sse4_2 x2apic popcnt aes hypervisor lahf_lm ida arat dtherm
bogomips	: 4788.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 40 bits physical, 48 bits virtual
power management:

processor	: 1
vendor_id	: GenuineIntel
cpu family	: 6
model		: 47
model name	: Intel(R) Xeon(R) CPU E7- 4870  @ 2.40GHz
stepping	: 2
microcode	: 52
cpu MHz		: 2394.000
cache size	: 30720 KB
physical id	: 0
siblings	: 4
core id		: 1
cpu cores	: 4
apicid		: 1
initial apicid	: 1
fpu		: yes
fpu_exception	: yes
cpuid level	: 11
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts mmx fxsr sse sse2 ss ht syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts xtopology tsc_reliable nonstop_tsc aperfmperf unfair_spinlock pni pclmulqdq ssse3 cx16 sse4_1 sse4_2 x2apic popcnt aes hypervisor lahf_lm ida arat dtherm
bogomips	: 4788.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 40 bits physical, 48 bits virtual
power management:

processor	: 2
vendor_id	: GenuineIntel
cpu family	: 6
model		: 47
model name	: Intel(R) Xeon(R) CPU E7- 4870  @ 2.40GHz
stepping	: 2
microcode	: 52
cpu MHz		: 2394.000
cache size	: 30720 KB
physical id	: 0
siblings	: 4
core id		: 2
cpu cores	: 4
apicid		: 2
initial apicid	: 2
fpu		: yes
fpu_exception	: yes
cpuid level	: 11
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts mmx fxsr sse sse2 ss ht syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts xtopology tsc_reliable nonstop_tsc aperfmperf unfair_spinlock pni pclmulqdq ssse3 cx16 sse4_1 sse4_2 x2apic popcnt aes hypervisor lahf_lm ida arat dtherm
bogomips	: 4788.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 40 bits physical, 48 bits virtual
power management:

processor	: 3
vendor_id	: GenuineIntel
cpu family	: 6
model		: 47
model name	: Intel(R) Xeon(R) CPU E7- 4870  @ 2.40GHz
stepping	: 2
microcode	: 52
cpu MHz		: 2394.000
cache size	: 30720 KB
physical id	: 0
siblings	: 4
core id		: 3
cpu cores	: 4
apicid		: 3
initial apicid	: 3
fpu		: yes
fpu_exception	: yes
cpuid level	: 11
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts mmx fxsr sse sse2 ss ht syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts xtopology tsc_reliable nonstop_tsc aperfmperf unfair_spinlock pni pclmulqdq ssse3 cx16 sse4_1 sse4_2 x2apic popcnt aes hypervisor lahf_lm ida arat dtherm
bogomips	: 4788.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 40 bits physical, 48 bits virtual
power management:

processor	: 4
vendor_id	: GenuineIntel
cpu family	: 6
model		: 47
model name	: Intel(R) Xeon(R) CPU E7- 4870  @ 2.40GHz
stepping	: 2
microcode	: 52
cpu MHz		: 2394.000
cache size	: 30720 KB
physical id	: 1
siblings	: 4
core id		: 0
cpu cores	: 4
apicid		: 4
initial apicid	: 4
fpu		: yes
fpu_exception	: yes
cpuid level	: 11
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts mmx fxsr sse sse2 ss ht syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts xtopology tsc_reliable nonstop_tsc aperfmperf unfair_spinlock pni pclmulqdq ssse3 cx16 sse4_1 sse4_2 x2apic popcnt aes hypervisor lahf_lm ida arat dtherm
bogomips	: 4788.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 40 bits physical, 48 bits virtual
power management:

processor	: 5
vendor_id	: GenuineIntel
cpu family	: 6
model		: 47
model name	: Intel(R) Xeon(R) CPU E7- 4870  @ 2.40GHz
stepping	: 2
microcode	: 52
cpu MHz		: 2394.000
cache size	: 30720 KB
physical id	: 1
siblings	: 4
core id		: 1
cpu cores	: 4
apicid		: 5
initial apicid	: 5
fpu		: yes
fpu_exception	: yes
cpuid level	: 11
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts mmx fxsr sse sse2 ss ht syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts xtopology tsc_reliable nonstop_tsc aperfmperf unfair_spinlock pni pclmulqdq ssse3 cx16 sse4_1 sse4_2 x2apic popcnt aes hypervisor lahf_lm ida arat dtherm
bogomips	: 4788.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 40 bits physical, 48 bits virtual
power management:

processor	: 6
vendor_id	: GenuineIntel
cpu family	: 6
model		: 47
model name	: Intel(R) Xeon(R) CPU E7- 4870  @ 2.40GHz
stepping	: 2
microcode	: 52
cpu MHz		: 2394.000
cache size	: 30720 KB
physical id	: 1
siblings	: 4
core id		: 2
cpu cores	: 4
apicid		: 6
initial apicid	: 6
fpu		: yes
fpu_exception	: yes
cpuid level	: 11
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts mmx fxsr sse sse2 ss ht syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts xtopology tsc_reliable nonstop_tsc aperfmperf unfair_spinlock pni pclmulqdq ssse3 cx16 sse4_1 sse4_2 x2apic popcnt aes hypervisor lahf_lm ida arat dtherm
bogomips	: 4788.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 40 bits physical, 48 bits virtual
power management:

processor	: 7
vendor_id	: GenuineIntel
cpu family	: 6
model		: 47
model name	: Intel(R) Xeon(R) CPU E7- 4870  @ 2.40GHz
stepping	: 2
microcode	: 52
cpu MHz		: 2394.000
cache size	: 30720 KB
physical id	: 1
siblings	: 4
core id		: 3
cpu cores	: 4
apicid		: 7
initial apicid	: 7
fpu		: yes
fpu_exception	: yes
cpuid level	: 11
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts mmx fxsr sse sse2 ss ht syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts xtopology tsc_reliable nonstop_tsc aperfmperf unfair_spinlock pni pclmulqdq ssse3 cx16 sse4_1 sse4_2 x2apic popcnt aes hypervisor lahf_lm ida arat dtherm
bogomips	: 4788.00
clflush size	: 64
cache_alignment	: 64
address sizes	: 40 bits physical, 48 bits virtual
power management:



Memory: 4k page, physical 32880152k(3998716k free), swap 16515068k(15621172k free)

vm_info: Java HotSpot(TM) 64-Bit Server VM (24.80-b11) for linux-amd64 JRE (1.7.0_80-b15), built on Apr 10 2015 19:53:14 by "java_re" with gcc 4.3.0 20080428 (Red Hat 4.3.0-8)

time: Tue Jun 19 15:16:12 2018
elapsed time: 318861 seconds

