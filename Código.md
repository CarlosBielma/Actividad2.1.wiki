A continuación se explican los dos códigos desarrollados para esta actividad, ambos utilizan el método Runge-Kutta 4 orden
# Se explicará el código desarrollado en secuencial.
Se incluyen las librerías a usarse y la constante Pi
```
#include <stdio.h>
#include <math.h>
#include "omp.h"
#define M_PI 3.14159265358979323846
```
Se crean los punteros para manipular los archivos que contendrán los resultados
```
   FILE *fptr5;
   FILE *fptr6;
   FILE *fptr7;
   FILE *fptr8;
```
Se declaran las funciones que van a usarse para calcular las ecuaciones diferenciales
```
void funcE();
void funcF();
void funcG();
void funcH();
```
Se manda a llamar a cada función que resuelve una de las cuatro ecuaciones diferenciales y se toma el tiempo que tarda todo el proceso con el omp_get_wtime().
```
void main()
{
    const double startTime = omp_get_wtime();
    (void)funcE();
    (void)funcF();
    (void)funcG();
    (void)funcH();
    const double endTime = omp_get_wtime();
    printf("tomo (%lf) segundos\n",(endTime - startTime));

}
```
Esta función se encarga del cálculo de la ecuación diferencial 1 en un rango de 0 a Pi con condiciones iniciales en Pi/4 y utilizando 50,000 puntos.
```
void funcE(){
    long N = 50000;
    fptr5=fopen("RungeInt1Sec.txt","w");
    //printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
    fprintf(fptr5, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=M_PI/4, t0=0,a=0.0,b=M_PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(fptr5, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(t*exp(3*t)-(2*w));
        k2=h*(((t+(0.5*h))*exp(3*((t+(0.5*h))))-(2*(w+(0.5*k1)))));  
        k3=h*(((t+(0.5*h))*exp(3*((t+(0.5*h))))-(2*(w+(0.5*k2)))));  
        k4=h*(((t+h)*exp(3*((t+h)))-(2*(w+k3))));
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        fprintf(fptr5, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
        }

   fclose(fptr5);
}
```
Esta función se encarga del cálculo de la ecuación diferencial 2 en un rango de 0 a Pi con condiciones iniciales en Pi/4 y utilizando 50,000 puntos.
```
void funcF(){
    long N = 50000;
    fptr6=fopen("RungeInt2Sec.txt","w");
    //printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
    fprintf(fptr6, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=M_PI/4, t0=0,a=0.0,b=M_PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(fptr6, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(pow((t-w),2)+1.0);
        k2=h*(pow(((t+(0.5*h))-(w+(0.5*k1))),2)+1.0); 
        k3=h*(pow(((t+(0.5*h))-(w+(0.5*k2))),2)+1.0); 
        k4=h*(pow(((t+h)-(w+k3)),2)+1.0);
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        fprintf(fptr6, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
        }

   fclose(fptr6);
}
```
Esta función se encarga del cálculo de la ecuación diferencial 3 en un rango de 0 a Pi con condiciones iniciales en Pi/4 y utilizando 50,000 puntos.
```
void funcG(){
    long N = 50000;
    fptr7=fopen("RungeInt3Sec.txt","w");
    //printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
    fprintf(fptr7, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=M_PI/4, t0=0,a=0.0,b=M_PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(fptr7, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(1.0 + (w/t));
        k2=h*(1.0 + ((w+(0.5*k1))/(t+(0.5*h)))); 
        k3=h*(1.0 + ((w+(0.5*k2))/(t+(0.5*h))));
        k4=h*h*(1.0 + ((w+k3)/(t+h)));
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        fprintf(fptr7, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
        }

   fclose(fptr7);
}
```
Esta función se encarga del cálculo de la ecuación diferencial 4 en un rango de 0 a Pi con condiciones iniciales en Pi/4 y utilizando 50,000 puntos.
```
void funcH(){
    long N = 50000;
    fptr8=fopen("RungeInt4Sec.txt","w");
    //printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
    fprintf(fptr8, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=M_PI/4, t0=0,a=0.0,b=M_PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(fptr8, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(cos(2*t*w)+sin(3*t*w));
        k2=h*(cos(2*(t+(0.5*h))*(w+(0.5*k1)))+sin(3*(t+(0.5*h))*(w+(0.5*k1)))); 
        k3=h*(cos(2*(t+(0.5*h))*(w+(0.5*k2)))+sin(3*(t+(0.5*h))*(w+(0.5*k2))));
        k4=h*(cos(2*(t+h)*(w+k3))+sin(3*(t+h)*(w+k3))); 
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        fprintf(fptr8, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
        }

   fclose(fptr8);
}
```
# Se explicará el código desarrollado con Thread Level Parallelism (TLP).

Se incluyen las librerías a usarse y la constante Pi
```
#include <stdio.h>
#include <math.h>
#include "omp.h"
#define M_PI 3.14159265358979323846
```
Se crean los punteros para manipular los archivos que contendrán los resultados
```
   FILE *fptr5;
   FILE *fptr6;
   FILE *fptr7;
   FILE *fptr8;
```
Se definen los threads que se van a usar, así como la declaración de las funciones para calcular las ecuaciones diferenciales
```
#define NUM_THREADS 4

void funcE();
void funcF();
void funcG();
void funcH();
```
Se crea la paralelización de threads con la función pragma sections y a cada sección se le encomienda una función que resuelve una de las cuatro ecuaciones diferenciales, también se toma el tiempo que tarda todo el proceso con el omp_get_wtime().
```
void main()
{
    omp_set_num_threads(NUM_THREADS);
    const double startTime = omp_get_wtime();

    #pragma omp parallel
    {
        #pragma omp sections
        {
            #pragma omp section
            (void)funcE();
            #pragma omp section
            (void)funcF();
            #pragma omp section
            (void)funcG();
            #pragma omp section
            (void)funcH();
        }
    }
    const double endTime = omp_get_wtime();
    printf("tomo (%lf) segundos\n",(endTime - startTime));

}
```
Esta función se encarga del cálculo de la ecuación diferencial 1 en un rango de 0 a Pi con condiciones iniciales en Pi/4 y utilizando 50,000 puntos.
```

void funcE(){
    long N = 50000;
    fptr5=fopen("RungeInt1.txt","w");
    //printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
    fprintf(fptr5, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=M_PI/4, t0=0,a=0.0,b=M_PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(fptr5, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(t*exp(3*t)-(2*w));
        k2=h*(((t+(0.5*h))*exp(3*((t+(0.5*h))))-(2*(w+(0.5*k1)))));  
        k3=h*(((t+(0.5*h))*exp(3*((t+(0.5*h))))-(2*(w+(0.5*k2)))));  
        k4=h*(((t+h)*exp(3*((t+h)))-(2*(w+k3))));
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        fprintf(fptr5, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
        }

   fclose(fptr5);
}
```
Esta función se encarga del cálculo de la ecuación diferencial 2 en un rango de 0 a Pi con condiciones iniciales en Pi/4 y utilizando 50,000 puntos.
```
void funcF(){
    long N = 50000;
    fptr6=fopen("RungeInt2.txt","w");
    //printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
    fprintf(fptr6, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=M_PI/4, t0=0,a=0.0,b=M_PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(fptr6, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(pow((t-w),2)+1.0);
        k2=h*(pow(((t+(0.5*h))-(w+(0.5*k1))),2)+1.0); 
        k3=h*(pow(((t+(0.5*h))-(w+(0.5*k2))),2)+1.0); 
        k4=h*(pow(((t+h)-(w+k3)),2)+1.0);
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        fprintf(fptr6, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
        }

   fclose(fptr6);
}
```
Esta función se encarga del cálculo de la ecuación diferencial 3 en un rango de 0 a Pi con condiciones iniciales en Pi/4 y utilizando 50,000 puntos.
```
void funcG(){
    long N = 50000;
    fptr7=fopen("RungeInt3.txt","w");
    //printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
    fprintf(fptr7, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=M_PI/4, t0=0,a=0.0,b=M_PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(fptr7, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(1.0 + (w/t));
        k2=h*(1.0 + ((w+(0.5*k1))/(t+(0.5*h)))); 
        k3=h*(1.0 + ((w+(0.5*k2))/(t+(0.5*h))));
        k4=h*h*(1.0 + ((w+k3)/(t+h)));
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        fprintf(fptr7, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
        }

   fclose(fptr7);
}
```
Esta función se encarga del cálculo de la ecuación diferencial 4 en un rango de 0 a Pi con condiciones iniciales en Pi/4 y utilizando 50,000 puntos.
```
void funcH(){
    long N = 50000;
    fptr8=fopen("RungeInt4.txt","w");
    //printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
    fprintf(fptr8, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=M_PI/4, t0=0,a=0.0,b=M_PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(fptr8, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(cos(2*t*w)+sin(3*t*w));
        k2=h*(cos(2*(t+(0.5*h))*(w+(0.5*k1)))+sin(3*(t+(0.5*h))*(w+(0.5*k1)))); 
        k3=h*(cos(2*(t+(0.5*h))*(w+(0.5*k2)))+sin(3*(t+(0.5*h))*(w+(0.5*k2))));
        k4=h*(cos(2*(t+h)*(w+k3))+sin(3*(t+h)*(w+k3))); 
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        fprintf(fptr8, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
        }

   fclose(fptr8);
}
```