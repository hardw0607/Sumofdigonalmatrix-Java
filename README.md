# Sumofdigonalmatrix-Java
Sumofdigonalmatrix Java
public class Sumofdiagonal {
    public static int sumofdiagonal(int matrix[][]){
        int sum = 0;
        for(int i = 0; i < matrix.length; i++){
            for(int j = 0; j < matrix[i].length; j++){
                if(i == j){
                    sum += matrix[i][j];
                }
                else if( i + j == matrix.length - 1){
                    sum += matrix[i][j];
                }
            }
        }
        return sum;
    }
    public static void main(String[] args) {
        int matrix[][] = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };
        int result = sumofdiagonal(matrix);
        System.out.println("The sum of diagonal elements is: " + result);

    }
    
}
# output
# the sum of diagonal matrix is  25


