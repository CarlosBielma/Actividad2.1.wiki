A continuación se explican el código desarrollado para esta actividad,
Se incluyen las librerías a usarse 
```
#include <stdio.h>
#include <stdlib.h>
```
En el main lo primero que se hace es crear los apuntadores para el manejo de los archivos que se van a usar
```
int main()
{
    FILE *image, *outputImage, *lecturas;
    image = fopen("pai0.bmp","rb");              //Imagen original a transformar
    outputImage = fopen("pai0gray.bmp","wb");    //Imagen transformada en escala de grises
```
Ahora se declaran las variables y los arreglos que guardaran los tonos de la imagen por cada pixel para luego generar el histograma
```
    long ancho;
    long alto;
    unsigned char r, g, b;               //Pixel
    unsigned char xx[54];
    int red[256]={0};
    int blue[256]={0};
    int green[256]={0};
    int gray[256]={0};
    int gray2[256]={0};
```
Se copia la cabecera con la que se estará trabajando
```
    for(int i=0; i<54; i++){
       xx[i] = fgetc(image);
      fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    } 
```
Se usan las líneas de la cabecera donde se guarda la información del ancho y alto de la imagen en píxeles
```
    ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
    printf("largo img %li\n",alto);
    printf("ancho img %li\n",ancho);
```
Ahora se lee el valor del tono para los colores rojo, azul y verde, de cada píxel
```
    while(!feof(image)){                                      
      b = fgetc(image);
      g = fgetc(image);
      r = fgetc(image);
```
Se hace la conversión a escala de grises
```
      unsigned char pixel = 0.3*r+0.59*g+0.1*b;
```
Se cuentan y almacenan la cantidad de píxeles por cada tono que aparece en la imagen rgb y en la de escala de grises
```
      blue[b]+=1;
      green[g]+=1;
      red[r]+=1;
      gray[pixel]+=1;
```
Se imprime la salida de la imagen de escala de grises
```
      fputc(pixel, outputImage);
      fputc(pixel, outputImage);
      fputc(pixel, outputImage);
    }
```
Se abre el archivo donde se vacía toda la información de los tonos rgb y escala de grises para posteriormente obtener su histograma
```
    lecturas=fopen("Histograma.txt","w");
    fprintf(lecturas, "Color\t Tono\t numero de repeticiones\n");
    printf("RED \n");
    for (int i = 0; i<=255; i++){
      printf("%d \n", red[i]);
      fprintf(lecturas, "%d\t %d \t Red\n", i, red[i]);
    }
    printf("BLUE \n");
    for (int i = 0; i<=255; i++){
      printf("%d \n", blue[i]);
      fprintf(lecturas, "%d\t %d \t Blue\n", i, blue[i]);
    }
    printf("GREEN \n");
    for (int i = 0; i<=255; i++){
      printf("%d \n", green[i]);
      fprintf(lecturas, "%d\t %d \t Green\n", i, green[i]);
    }
    printf("GRAY \n");
    for (int i = 0; i<=255; i++){
      printf("%d \n", gray[i]);
      fprintf(lecturas, "%d\t %d \t Gray\n", i, gray[i]);
    }
```
Se cierran los archivos y termina la ejecución del programa
```
    fclose(image);
    fclose(outputImage);
    return 0;
}

```