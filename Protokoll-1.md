```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package pigman.webpt.cryptoproto;

import java.math.BigInteger;
import java.util.Random;
import java.util.concurrent.BlockingQueue;

/**
 *
 * @author simon
 */
public class Destruct4 {
    public static final BigInteger P = new BigInteger("501645651011311865543459881" +
"103527895503076534540479074" +
"430301752383111205510814745" +
"150915769222029538271616265" +
"187852689524938529229181652" +
"437508374669137180409427187" +
"316048473796672026038921768" +
"4476157468082573");
    public static final BigInteger g = BigInteger.valueOf(2);
    public static String toS(BigInteger z){
        return String.format("%0171X", z);
    }
    private static Random r = new Random();
    public static BigInteger random(){
        byte[] d = new byte[86];
        r.nextBytes(d);
        return new BigInteger(1,d).mod(P);
    }
    private static void run(Runnable r){
        new Thread(r).start();
    }
    
    public static void x(){
        command(4);
    }
    
    private static void begpt(MsgSock bq2) {
        BigInteger[] a = { random(), random() };
        
        BigInteger[] A = { g.modPow(a[0], P), g.modPow(a[1], P) };
        
        bq2.put(A);
        /* ----------------------------------------------------- */
        BigInteger[] B = (BigInteger[])bq2.take();
        
        BigInteger[] K = {
            B[0].modPow(a[0], P),
            B[1].modPow(a[1], P),
        };
        
        /* ----------------------------------------------------- */
        BigInteger msg = BigInteger.ZERO;
        System.out.println("aK = "+toS(msg));
        msg = msg.xor(K[0].xor(K[1]));
        
        bq2.put(msg);
    }
    private static void intermed(MsgSock bq, MsgSock bq2){
        BigInteger t = random();
        BigInteger t1 = random();
        BigInteger t2 = random();
        BigInteger T1 = g.modPow(t1, P);
        BigInteger T2 = g.modPow(t2, P);
        BigInteger[] A = (BigInteger[])bq.take();
        BigInteger[] At = { A[1].modPow(t, P), T1, };
        bq2.put(At);
        /* ----------------------------------------------------- */
        BigInteger[] B = (BigInteger[])bq2.take();
        
        BigInteger[] Bt = { T2, B[0].modPow(t, P) };
        
        BigInteger[] K = {
            A[0].modPow(t2, P),
            B[1].modPow(t1, P),
        };
        
        bq.put(Bt);
        
        /* ----------------------------------------------------- */
        BigInteger a = (BigInteger)bq.take();
        bq2.put(a.xor(K[0].xor(K[1])));
    }
    private static void endpt(MsgSock bq){
        BigInteger[] A = (BigInteger[])bq.take();
        /* ----------------------------------------------------- */
        
        BigInteger[] b = { random(),random() };
        BigInteger[] B = { g.modPow(b[0], P), g.modPow(b[1], P) };
        
        BigInteger[] K = {
            A[0].modPow(b[0], P),
            A[1].modPow(b[1], P),
        };
        
        
        bq.put(B);
        
        /* ----------------------------------------------------- */
        BigInteger msg = (BigInteger)bq.take();
        msg = msg.xor(K[0].xor(K[1]) );
        System.out.println("bK = "+toS(msg));
    }
    
    
    private static void command(MsgSock bq, int i){
        if(i>0){
            int j=i-1;
            MsgSock[] s = MsgSock.pair();
            run(()->command(s[1],j));
            intermed(bq,s[0]);
        }else
            endpt(bq);
    }
    private static void command(int i){
        MsgSock[] s = MsgSock.pair();
        run(()->command(s[1],i));
        begpt(s[0]);
    }
    private static BigInteger[] stepIn(BigInteger[] i,BigInteger p){
        BigInteger[] ret = {
            
        };
        return ret;
    }
    private static BigInteger[] recurse(BigInteger[] base,BigInteger s) {
        BigInteger t = random();
        BigInteger[] x = {
            base[0].modPow(t, P),
            base[1].modPow(t, P),
            base[2].modPow(t, P),
        };
        s = s.xor(x[0]).xor(x[1]).xor(x[2]);
        System.out.println(s);
        return null;
    }
    private static BigInteger[] recurse(BigInteger[] base,BigInteger s,int d){
        
        s = s.xor(base[0]);
        return null;
    }
}
```
