import random

print('How many pencils would you like to use:')
while True:
    try:
        number_of_pencils = int(input())
    except ValueError:
        print('The number of pencils should be numeric')
        
    else:
        if number_of_pencils == 0:
            print('The number of pencils should be positive')
            print(number_of_pencils)
        elif number_of_pencils < 0:
            print('The number of pencils should be numeric')
        else:
            break
    pass
            
print('Who will be the first (John, Jack):')
while True:
    first_to_start = input()
    if   first_to_start == 'Jack' or first_to_start == 'John':
        break
    else:
        print("Choose between 'John' and 'Jack'")
    pass

turn_no = 0
while number_of_pencils >= 0:
    turn_no += 1
    print('|' * number_of_pencils)
    if number_of_pencils == 0:
        print(f'{first_to_start} won!')
        break
    print(f"{first_to_start}'s turn:")
    if first_to_start == 'John':
        while True:
            pencils_taken = input()
            if not(pencils_taken == '1' or pencils_taken == '2' or pencils_taken == '3'):
                print("Possible values: '1', '2' or '3'")
            else:
                number_of_pencils_taken = int(pencils_taken)
                if number_of_pencils_taken > number_of_pencils:
                    print('Too many pencils were taken')
                else:
                    first_to_start = 'Jack'
                    break
            pass
    else:
        if number_of_pencils%4 == 0:
            number_of_pencils_taken = 3
        elif (number_of_pencils+1)%4 == 0:
            number_of_pencils_taken = 2
        elif (number_of_pencils+2)%4 == 0:
            number_of_pencils_taken = 1
        elif number_of_pencils == 1:
            number_of_pencils_taken = 1
        else:
            number_of_pencils_taken = random.randint(1, 3)
        print(number_of_pencils_taken)
        first_to_start = 'John'
            
    number_of_pencils -= number_of_pencils_taken
