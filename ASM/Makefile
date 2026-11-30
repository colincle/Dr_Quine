NAME_1	= Colleen
NAME_2	= Grace
NAME_3	= Sully

all: $(NAME_1) $(NAME_2) $(NAME_3)

$(NAME_1): Colleen.s
	nasm -f elf64 Colleen.s -o Colleen.o && gcc Colleen.o -o $(NAME_1)
	rm -f Colleen.o

$(NAME_2): Grace.s
	nasm -f elf64 Grace.s -o Grace.o && gcc Grace.o -o $(NAME_2)
	rm -f Grace.o

$(NAME_3): Sully.s
	nasm -f elf64 Sully.s -o Sully.o && gcc Sully.o -o $(NAME_3)
	rm -f Sully.o

clean:

fclean: clean
	rm -f $(NAME_1) $(NAME_2) $(NAME_3)

re: fclean all

.PHONY: all clean fclean re
