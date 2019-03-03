```java
package Repaso;

import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.util.Scanner;

/*
20) (2,35 puntos). 
Escriba un programa en Java utilizando funciones (cada apartado una funcion) y mediante un menu que permita:
a)	Cargar en memoria las notas de N_AL alumnos, en sus N_EV evaluaciones y los nombres de dichos alumnos. 
El numero de evaluaciones vendra determinado por el usuario, pero no el numero de alumnos que terminara cuando se introduzca un numero.
b)	Calcular la media de cada alumno en todas las evaluaciones
c)	Calcular la media de todos los alumnos en cada evaluacion.
d)	Calcular la media global de todos los alumnos.
e)	Ver en pantalla toda la informacion con el siguiente formato y ordenado descendientemente por la media de cada alumno:
LISTADO DE NOTAS POR MEDIA (ORDEN DESC.)
ALUMNO          EVAL.0          EVAL.1          EVAL.2          EVAL.3
Patricia	5,00		6,00		7,00		6,00
Toribio		4,00		5,00		6,00		5,00
Jose		7,00		3,55		4,00		3,52
MEDIA           4,00		4,85		5,67		4,84
f)	Guardar en un fichero binario toda la informacion no calculada, es decir, nombres y notas. El nombre del fichero se solicita al usuario.

*/

public class Kat {

    public static void main(String[] args) {
        String [] alumnos=new String[3];
        System.out.println("tamanyo");
        int tam=new Scanner(System.in).nextInt();
        
        String [] evaluaciones=new String[tam+1];
        int [][] notas=new int[3][tam];
        Scanner tec=new Scanner(System.in);
        System.out.println("nombre alumnos");
        for (int i = 0; i < alumnos.length; i++) {
            alumnos[i]=tec.next();
            for (int j = 0; j <notas[i].length; j++) {
                System.out.println("notas");
            notas[i][j]=tec.nextInt();
            }
            System.out.println("Nombre: ");
        }
        int cont=0;
        evaluaciones[0]="alumno";
        for (int i = 1; i < evaluaciones.length; i++) {
            evaluaciones[i]="eva "+cont;
            cont++;
        }
        int [] mAlumno=new int[3];
        for (int i = 0; i <notas.length; i++) {
            for (int j = 0; j < notas[i].length; j++) {
                mAlumno[i]+=notas[i][j];
            }
            mAlumno[i]/=tam;
            
        }
        int [] mEval=new int[tam];
        for (int i = 0; i <notas.length; i++) {
            for (int j = 0; j < notas[i].length; j++) {
            mEval[j]+=notas[i][j];    
            }
            
        }
        for (int i = 0; i < mEval.length; i++) {
            mEval[i]/=tam;
        }
        
        int mediaT=0;
        for (int i = 0; i <mAlumno.length; i++) {
            mediaT+=mAlumno[i];
        }
        mostrar(alumnos,notas,evaluaciones,mEval,mAlumno,mediaT);
        ordenar(mAlumno,alumnos,notas);
        mostrar(alumnos,notas,evaluaciones,mEval,mAlumno,mediaT);
        
        try{
        DataOutputStream dos = new DataOutputStream(new FileOutputStream(new File("suficiencia1.dat")));
        while(true) {
            dos.writeByte(tam);
        }
       
        }
        catch(Exception E){
            
        }
  
        
    }    
    private static void mostrar(String [] alumnos,int [][] notas,String[] evaluaciones,int [] mEval,int[] mAlumno,int mediaT){
        for (int i = 0; i < evaluaciones.length; i++) {
            System.out.print(evaluaciones[i]+"\t");
            
               
        }
         System.out.print("media");
        System.out.println("");
        for (int i = 0; i < notas.length; i++) {
            System.out.print(alumnos[i]+"\t");
           
            for (int j = 0; j < notas[i].length; j++) {
                System.out.print(notas[i][j]+"\t");
            }
            System.out.print(mAlumno[i]+"\n");
            
        }
        System.out.print("media"+"\t");
        for (int i = 0; i < mEval.length; i++) {
            System.out.print(mEval[i]+"\t");
        }
        System.out.print(mediaT);
        System.out.println("");
    }
    private static void ordenar(int []mAlumno,String []nombre,int [][]notas){
        for (int i = 0; i < mAlumno.length-1; i++) {
            for (int j = 1; j <mAlumno.length; j++) {
                int aux=0;
                String auxn="";
                int []auxm=new int[notas.length];
                if(mAlumno[i]<mAlumno[j]){
                    aux=mAlumno[i];
                    mAlumno[i]=mAlumno[j];
                    mAlumno[j]=aux;
                    auxn=nombre[i];
                    nombre[i]=nombre[j];
                    nombre[j]=auxn;
                    for (int k = 0; k < notas[i].length; k++) {
                        auxm[k]=notas[i][k];
                        notas[i][k]=notas[j][k];
                        notas[j][k]=auxm[k];
                        
                    }
                }
            }
            
        }
    }
}