# calculadora-cient-ficaimport java.util.Scanner;
public class CalculadoraCientifica{
    public static void main(String[] args) {
        Scanner(System.in);
        int opcion;
        double num1, num2, resultado;
        do {
            System.out.println("== CALCULADORA CIENTIFICA (:===");
            System.out.println("1 suma");
            System.out.println("2 resta");
            System.out.println("3 multiplicacion");
            System.out.println("4 division");
            System.out.println("5 potencia");
            System.out.println("6 raiz cuadrada");
            System.out.println("7 seno");
            System.out.println("8 coseno");
            System.out.println("9 tangente");
            System.out.println("10 area del circulo");
            System.out.print("11 area del triangulo: ");
            System.out.println("0 salir");
            System.out.print("Seleccione una opcion: ");
            opcion = scanner.nextInt();
            switch (opcion) {
                case 1:
                    System.out.print("Ingrese el primer numero: ");
                    num1 = scanner.nextDouble();
                    System.out.print("Ingrese el segundo numero: ");
                    num2 = scanner.nextDouble();
                    resultado = num1 + num2;
                    System.out.println("El resultado de la suma es: " + resultado);
                    break;
                case 2:
                    System.out.print("Ingrese el primer numero: ");
                    num1 = scanner.nextDouble();
                    System.out.print("Ingrese el segundo numero: ");
                    num2 = scanner.nextDouble();
                    resultado = num1 - num2;
                    System.out.println("El resultado de la resta es: " + resultado);
                    break;
                case 3:
                    System.out.print("Ingrese el primer numero: ");
                    num1 = scanner.nextDouble();
                    System.out.print("Ingrese el segundo numero: ");
                    num2 = scanner.nextDouble();
                    resultado = num1 * num2;
                    System.out.println("El resultado de la multiplicacion es: " + resultado);
                    break;
                case 4:
                    System.out.print("Ingrese el primer numero: ");
                    num1 = scanner.nextDouble();
                    System.out.print("Ingrese el segundo numero: ");
                    num2 = scanner.nextDouble();
                    if (num2 != 0) {
                        resultado = num1 / num2;
                        System.out.println("El resultado de la division es: " + resultado);
                    } else {
                        System.out.println("Error: No se puede dividir por cero.");
                    }
                    break;
                case 5:
                    System.out.print("Ingrese la base: ");
                    num1 = scanner.nextDouble();
                    System.out.print("Ingrese el exponente: ");
                    num2 = scanner.nextDouble();
                    resultado = Math.pow(num1, num2);
                    System.out.println("El resultado de la potencia es: " + resultado);
                    break;
                case 6:
                    System.out.print("Ingrese un numero: ");
                    num1 = scanner.nextDouble();
                    resultado = Math.sqrt(num1);
                    System.out.println("El resultado de la raiz cuadrada es: " + resultado);
                    break;
                 case 7:
                    System.out.print("ingrese angulo: ");
                    num1 = scanner.nextDouble();
                    resultado = Math.sin(Math.toRadians(num1));
                    System.out.println("El resultado del seno es: " + resultado);
                    break;
                    case 8: 
                    System.out.print("ingrese angulo: ");
                    num1 = scanner.nextdouble();
                    resultado = Math.cos(Math.toRadians(num1));
                    System.out.println("El resultado del coseno es: " + resultado);
                    break; 
                    case 9:
                    System.out.print("ingrese angulo: ");
                    num1 = scanner.nextDouble();
                    resultado = Math.tan(Math.toRadians(num1));
                    System.out.println("El resultado de la tangente es: " + resultado);
                    break;
                    case 10:
                    System.out.print("Ingrese el radio del circulo: ");
                    num1 = scanner.nextDouble();
                    resultado = Math.PI * Math.pow(num1, 2);
                    System.out.println("El area del circulo es: " + resultado);
                    break;
                    case 11:
                    System.out.print("Ingrese la base del triangulo: ");
                    num1 = scanner.nextDouble();
                    System.out.print("Ingrese la altura del triangulo: ");
                    num2 = scanner.nextDouble();
                    resultado = (num1 * num2) / 2;
                    System.out.println("El area del triangulo es: " + resultado);
                    break;
                case 0:
                    System.out.println("Saliendo de la calculadora. ¡Hasta luego!");
                    break;
                    default:
                    System.out.println("Opcion no valida. Por favor, seleccione una opcion del menu.");
            }        } while (opcion != 0);
            scanner.close();
    }
        }
 
