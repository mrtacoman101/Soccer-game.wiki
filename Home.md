Welcome to the Soccer-game wiki!
This is a small project that is pretty fun to any soccer fans or fifa players. 

This is some code on how the players were created: 

#palyers
#goalkeeper
homegk_x = 50
homegk_y = 350
speed = 5
awaygk_x = 950
awaygk_y = 350
#home
homep1_x = 200
homep1_y = 350
homep2_x = 250
homep2_y = 250
homep3_x = 250
homep3_y = 500
#away
awayp1_x = 750
awayp1_y = 350
awayp2_x = 700
awayp2_y = 250
awayp3_x = 700
awayp3_y = 500
#ball
ball_x = 500
ball_y = 350
#player to control
home_index = 0 #goalie
away_index = 0 #goalie

As you can see, each player has there own position on the field to start. The two goalkeepers start in the net whilst the players are upfront. You can control the players when you switch the keys  


The game is still a work in progress but 
all_rect = pygame.draw.rect(screen, GOLD, (ball_x - 10, ball_y - 10, 20, 20), 1)
	pygame.draw.rect(screen, WHITE, (40,60,100,70))
	screen.blit(text, text_rect)
	screen.blit(text2, text_rect2)
	#player movements
	keystate = pygame.key.get_pressed()
	#select which player to controlg
	if keystate[pygame.K_g]:
		home_index = 0
	if keystate[pygame.K_c]:
		home_index = 1
	
	if keystate[pygame.K_l]:
		away_index = 0
	if keystate[pygame.K_m]:
		away_index = 1
		
	if keystate[pygame.K_w]:
		if home_index == 0:
			homegk_y = homegk_y - speed
		if home_index == 1:
			homep1_y = homep1_y - speed
		if home_index == 2:
			homep2_y = homep2_y - speed
	if keystate[pygame.K_s]:
		if home_index == 0:
			homegk_y = homegk_y + speed
		if home_index == 1:
			homep1_y = homep1_y + speed
		if home_index == 2:
			homep2_y = homep2_y - speed
	if keystate[pygame.K_d]:
		if home_index == 0:
			homegk_x = homegk_x + speed
		if home_index == 1:
			homep1_x = homep1_x + speed
		if home_index == 2:
			homep2_x = homep2_x - speed
	if keystate[pygame.K_a]:
		if home_index == 0:
			homegk_x = homegk_x - speed
		if home_index == 1:
			homep1_x = homep1_x - speed
		if home_index == 2:
			homep2_x = homep2_x - speed
			
	if keystate[pygame.K_UP]:
		if away_index == 0:
			awaygk_y = awaygk_y - speed
		if away_index == 1:
			awayp1_y = awayp1_y - speed
		if away_index == 2:
			awayp2_y = awayp2_y - speed
	if keystate[pygame.K_DOWN]:
		if away_index == 0:
			awaygk_y = awaygk_y + speed
		if away_index == 1:
			awayp1_y = awayp1_y + speed
		if away_index == 2:
			awayp2_y = awayp2_y - speed
	if keystate[pygame.K_RIGHT]:
		if away_index == 0:
			awaygk_x = awaygk_x + speed
		if away_index == 1:
			awayp1_x = awayp1_x + speed
		if away_index == 2:
			awayp2_y = awayp2_y - speed
	if keystate[pygame.K_LEFT]:
		if away_index == 0:
			awaygk_x = awaygk_x - speed
		if away_index == 1:
			awayp1_x = awayp1_x - speed
		if away_index == 2:
			awayp2_y = awayp2_y - speed