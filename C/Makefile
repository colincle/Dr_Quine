CC		= clang
CFLAGS	= -Wall -Wextra -Werror

NAME_1	= Colleen
NAME_2	= Grace
NAME_3	= Sully

all: $(NAME_1) $(NAME_2) $(NAME_3)

$(NAME_1): Colleen.c
	$(CC) $(CFLAGS) -o $(NAME_1) Colleen.c

$(NAME_2): Grace.c
	$(CC) $(CFLAGS) -o $(NAME_2) Grace.c

$(NAME_3): Sully.c
	$(CC) $(CFLAGS) -o $(NAME_3) Sully.c

clean:

fclean: clean
	rm -f $(NAME_1) $(NAME_2) $(NAME_3)

re: fclean all

.PHONY: all clean fclean re
