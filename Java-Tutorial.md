Hello! Welcome to Team 2530's Java Tutorial! This is a basic overview of Java programming in general, and more in depth tutorials can be found [here](https://www.w3schools.com/java/) 

Throughout this Tutorial, a bit of code will be referenced which runs [Langton's Ant](https://en.wikipedia.org/wiki/Langton%27s_ant).

The code below is the entire program. I would recommend that you put this code into some sort of editor so you can see what is going on.

```
class Main {
  public static final String ANSI_RED = "\u001B[31m";
  public static final String ANSI_RESET = "\u001B[0m";
  public static final String ANSI_BLACK = "\u001B[30m";
  public static void main(String[] args) {
    int matrixSize = 75;
    int direction = 1;
    int realAntX = matrixSize / 2;
    int realAntY = matrixSize / 2;
    int[] antNew = {0 , 0};
    boolean switchedDirections = false;
    int matrix[][] = makeMatrix(matrixSize);
    
    // moves before the ant stops
    int ticks = 11000;

    
    System.out.println();
    printMatrix(matrix , matrixSize);
    matrix[matrixSize / 2][matrixSize / 2] = 1;
    System.out.println();
    int iterations = 0;

    while(ticks > iterations){
      // return new position of ant
      System.out.println(direction);
      antNew = moveAnt(realAntX, realAntY, direction);
      realAntX = antNew[0];
      realAntY = antNew[1];
      // determine the direction we want the ant to go
      direction = direction(direction, matrix, realAntX, realAntY);
      // set the matrix to the opposite number
      matrix[realAntX][realAntY] = matrixGet(realAntX, realAntY, matrix);
       
    // printMatrix(matrix, matrixSize);
    // System.out.println();
    // System.out.println(anty + " " + antx);
    iterations += 1;
  }
  System.out.println();
  printMatrix(matrix , matrixSize);
}

  public static int[][] makeMatrix(int size){
    return new int[size][size];
  }
  public static void printMatrix(int[][] m, int size){
    for(int i = 0; i < size  ; i++) {
      System.out.println();
      for(int a = 0; a < size ; a++){
        if(m[i][a] == 1) {
          System.out.print(ANSI_RED + m[i][a] + ANSI_RESET +  " ");
        } else {
          System.out.print(ANSI_BLACK + m[i][a] + ANSI_RESET + " ");
        }
        
      }
    }
  }
  public static int[] moveAnt(int antx, int anty, int dir){
    if(dir == 1){
      anty += 1;
    } else if (dir == 3){
      anty -= 1;
    }
    if (dir == 2){
      antx += 1;
    } else if (dir == 4){
      antx -= 1;
    }
    int[] newAnt = {antx, anty};
    return newAnt;
  }


  public static int direction(int dir, int[][] m , int antx, int anty){
    if (m[antx][anty] == 1){
      dir += 1;
    } else if (m[antx][anty] == 0){
      dir -= 1;
    }
    if(dir > 4) {
      dir = 1;
    } else if(dir < 1) {
      dir = 4;
    }
    return dir;
  }
  public static int matrixGet(int antx, int anty, int[][] m){
    if(m[antx][anty] == 1){
      return 0;
    } else if (m[antx][anty] == 0){
      return 1;
    }
    return 200;
  }
}
```

This may seem like a lot, but don't worry, I will break it down into little parts that will make sense in the end.

