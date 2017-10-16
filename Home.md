I was asked this question in a recent job interview. Do you have any idea to come up with an efficient way to solve it?

> You are given two paper strips. On each strip, numbers are written in random order.<br>
Cut the original paper strip into several pieces and rearrange those pieces to form the desired sequence.<br>
Write a function that returns the minimum number of cut pieces needed to perform the described operation.<br>
For example the following code should display 3 because the pieces used should be<br> (1), (4,3), and (2) <br>
int[] original = int[] {1, 4, 3, 2};<br>
int[] desired = int[] {1, 2, 4, 3};

I did came up with a solution
My approach :

	public static int minPieces(int[] original, int[] desired) {
		int minPieces = 0;
		int originalPosition = 0;

		// Take 1st element from desired list
		int desiredPosition = 0;
		for (int i = 0; i < desired.length; i++) {
			int ElementFromDesiredList = desired[desiredPosition];

			// Find this element selected above in the orinial list
			for (int O = 0; O < original.length; O++) {
				if (original[O] == ElementFromDesiredList) {
					minPieces += 1;
					System.out.println("Count was : " + minPieces);
					originalPosition = O;
					System.out.println("1# Element pushed was " + original[originalPosition]);
					break;
				}
			}

			// Check if next element from desired is the next element of original also
			if ((originalPosition + 1 < original.length) && (desiredPosition + 1 < desired.length)
					&& (desired[desiredPosition + 1] == original[originalPosition + 1])) {
				// run a loop for remaining elements in original list
				for (int k = originalPosition + 1; k < original.length; k++) {
					// check if the next element is same in both lists
					if (desired[desiredPosition + 1] == original[originalPosition + 1]) {
						// push the prev element in the copied list
						System.out.println("2# Element pushed was " + original[originalPosition + 1]);

						// increment the position for both the lists
						originalPosition = originalPosition + 1;
						desiredPosition = desiredPosition + 1;
					} else {
						desiredPosition = desiredPosition + 1;
						break;
					}
				}
				desiredPosition = desiredPosition + 1;
			} else if ((originalPosition + 1 < original.length) && (desiredPosition + 1 < desired.length)
					&& desired[desiredPosition + 1] != original[originalPosition + 1]) {
				desiredPosition = desiredPosition + 1;
			} else if ((originalPosition + 1) > original.length) {
				ElementFromDesiredList = desired[desiredPosition + 1];
				System.out.println("3# Element pushed was " + ElementFromDesiredList);
				break;
			} else if (desiredPosition + 1 >= desired.length) {
				i = desired.length;
				return minPieces;
			}
		}
		return minPieces;
	}

This works correctly for :

    int[] desired= new int[] { 1, 4, 3, 2 };
	int[] original = new int[] { 1, 2, 4, 3 };
    
But not for :

    int[] original = int[] {1, 4, 3, 2};
    int[] desired = int[] {1, 2, 4, 3};

Also I tried with the below and it works like a charm :

    int[] original = new int[] { 1, 2, 4, 3, 5 };
	int[] desired = new int[] { 1, 4, 3, 5, 2 };

Any ideas where I am going wrong or any way to solve this efficiently??