    tasklet = tasklet("tasklet_test/Example", {"Hello Tasklet"} );
    tasklet.start()
    tasklet.pause()
    tasklet.serialize(outstream)
    tasklet.terminate()

    ....
    tasklet = tasklet(inputstream, reference_updator);
    tasklet.reactivate()
 
reference는 자신의 operation을 가지고 있다.
 
reference의 operation
   '=' assignment
   '+' additive
   '*' 

    ref<rmi:imu> a : Integer = Integer()
    ref<soap> a = Integer()
    ref<soap> a = Integer()
    var a = Object()
    seg a = Object()