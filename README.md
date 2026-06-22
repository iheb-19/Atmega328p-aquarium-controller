# Atmega328p-aquarium-controller
/*
The candidate is to design an application capable of simulating the control of a
timed aquarium tank. The aquarium has a water recirculation pump that operates
at four different water exchange rates:
Water Exchange Rate Slow Medium Fast Maximum
Operating Period [ms] 1000 750 500 500
Duty cycle with motor on [ms] 100 100 100 375
The application also includes a timer that sets the total duration of the
water change, which can take two values: 7 or 10 seconds. The
configuration of the timer values and the water exchange rate must
be set before starting the system, using the (B7). When the
start button is pressed, LED L5 lights up to indicate that the system is running, and
LED L4 is activated, simulating control of the water pump using the
timings specified for the mode selected at startup.
The water replacement rate is selected using button B2,
which, when pressed, cycles through the four possible modes. The
selected mode must also be displayed using LEDs L0 and L1 as
follows: slow -> L0 and L1 off; medium -> L0 on and L1 off; fast -> L0 off
and L1 on; maximum -> L0 and L1 on.
The timer value is set using button B6, and its
value must be indicated by LED L2 (L2 off = 7-second timer, L2 on =
10-second timer).
During operation, presses of the mode and timer buttons must
be ignored. The system continues to operate indefinitely, restarting
the selected cycle every 23 seconds; it stops (L5 and L4 off)
when the stop button (B4) is pressed twice, returning to its initial
operating conditions.
*/


#include <avr/io.h>
#include <avr/interrupt.h>

#define B2 (1<<PIND2)
#define B3 (1<<PIND3)
#define B4 (1<<PIND4)
#define B5 (1<<PIND5)
#define B6 (1<<PIND6)
#define B7 (1<<PIND7)
//1101 0100 = 0xd4

typedef enum {MODALITA, START, WAIT}states_t;
	states_t statocorrente = MODALITA;
	
volatile uint16_t pressed;
volatile uint16_t old=0xff;

volatile uint16_t tick;
volatile uint16_t ciclo;

volatile uint16_t velocita=0;
volatile uint16_t durata=0;
volatile uint16_t secondi=0;
volatile uint16_t esci=0;


int main(void)
{
	DDRC |= 0x3f;
	PORTC &=~ 0x3f;
	
	DDRD &=~ 0xfc;
	PORTD |= 0xfc;
	
	TCCR0A |= (1<<WGM01);
	TIMSK0 |= (1<<OCIE0A);
	OCR0A = 77; //-----> 5ms
	
	TCCR1B |= (1<<WGM12);
	TIMSK1 |= (1<<OCIE1A);
	OCR1A = 7812; //-----> 0,5s
	
	PCICR |= (1<<PCIE2);
	PCMSK2 |= 0xd4;
	
	
	/*attivazione timer
	TCCR0B |= (1<<CS00)|(1<<CS02);
	TCCR1B |= (1<<CS10)|(1<<CS12);
	*/
	
	sei();
    while(1)
    {
       switch(statocorrente)
	   { 
		   case MODALITA:
		   if (pressed == B2)
		   {
			   pressed=0;
			   velocita++;
			   if(velocita>3)
			   {
				   velocita=0;
			   }
			   PORTC = velocita;
		   }
		  
		   if(pressed==B6)
		   {
			   pressed=0;
			   durata++;
			   if (durata>1)
			   {
				   durata=0;
			   }
		   }
		   if(durata==0)
		   {
			   PORTC &=~ (1<<PORTC2);
			   secondi= 14;
		   }
		   if(durata==1)
		   {
			   PORTC |= (1<<PORTC2);
			   secondi= 20;
		   }
		   if(pressed==B7)
		   {
			   statocorrente= START;
			   tick=0;
			   ciclo=0;
			   pressed=0;
			   TCCR0B |= (1<<CS00)|(1<<CS02);
			   TCCR1B |= (1<<CS10)|(1<<CS12);
			   PORTC |= (1<<PORTC4);
			   PORTC |= (1<<PORTC5);
			   
		   }
		   break;
		   
		   case START:
		   if(ciclo==secondi)
		   {
			   tick=0;
			   ciclo=0;
			   pressed=0;
			   PORTC &=~ (1<<PORTC4);
			  //0 PORTC &=~ (1<<PORTC5);
			   statocorrente= WAIT;
		   }
		   
		   if(pressed==B4)
		   {
			   pressed=0;
			   esci++;
			   if(esci==2)
			   {
							tick=0;
			   			   ciclo=0;
			   			   pressed=0;
			   			   PORTC= 0x0;
			   			   TCCR0B &=~ (1<<CS00)|(1<<CS02);
			   			   TCCR1B &=~ (1<<CS10)|(1<<CS12);
			   			   durata=0;
			   			   secondi=0;
			   			   velocita=0;	
			   			   statocorrente= MODALITA;	   
			   }
			   
		   }
		   
		   break;
		   
		   case WAIT:
		   if(ciclo == 46)
		   {
			    tick=0;
			    ciclo=0;
			    pressed=0;
				PORTC |= (1<<PORTC4);
				PORTC |= (1<<PORTC5);
				statocorrente= START;
				
		   }
		   if(pressed==B4)
		   {
			   pressed=0;
			   esci++;
			   if(esci==2)
			   {
							tick=0;
			   			   ciclo=0;
			   			   pressed=0;
			   			   PORTC= 0x0;
			   			   TCCR0B &=~ (1<<CS00)|(1<<CS02);
			   			   TCCR1B &=~ (1<<CS10)|(1<<CS12);
			   			   durata=0;
			   			   secondi=0;
			   			   velocita=0;	
			   			   statocorrente= MODALITA;	   
			   }
			   
		   }
		   
		   break;
		   
	   }
    }
}
ISR(TIMER1_COMPA_vect)
{
	ciclo++;	
}
ISR(TIMER0_COMPA_vect)
{
	tick++;
	if(statocorrente==START)
	{
	
		if(velocita==0)
		{
			if(tick>=20)
			{
				 PORTC &=~ (1<<PORTC4);
			}
			if(tick==200)
			{
				PORTC |= (1<<PORTC4);
				tick=0;
			}
		}
		if(velocita==1)
		{
			if(tick>=20)
			{
				PORTC &=~ (1<<PORTC4);
			}
			if(tick==150)
			{
				PORTC |= (1<<PORTC4);
				tick=0;
			}
		}
		if(velocita==2)
		{
			if(tick>=20)
			{
				PORTC &=~ (1<<PORTC4);
			}
			if(tick==100)
			{
				PORTC |= (1<<PORTC4);
				tick=0;
			}
		}
		if(velocita==3)
		{
			if(tick>=75)
			{
				PORTC &=~ (1<<PORTC4);
			}
			if(tick==100)
			{
				PORTC |= (1<<PORTC4);
				tick=0;
			}
		}
		
	}
	
	
}
ISR(PCINT2_vect)
{
	uint16_t cambiamento = old^PIND;
	old= PIND;
	
	if (cambiamento&(1<<PIND2))
	{
		if ((old&(1<<PIND2))==0)
		{
			pressed= (1<<PIND2);
		}
	}
	if (cambiamento&(1<<PIND3))
	{
		if ((old&(1<<PIND3))==0)
		{
			pressed= (1<<PIND3);
		}
	}
	if (cambiamento&(1<<PIND4))
	{
		if ((old&(1<<PIND4))==0)
		{
			pressed= (1<<PIND4);
		}
	}
	if (cambiamento&(1<<PIND5))
	{
		if ((old&(1<<PIND5))==0)
		{
			pressed= (1<<PIND5);
		}
	}
	if (cambiamento&(1<<PIND6))
	{
		if ((old&(1<<PIND6))==0)
		{
			pressed= (1<<PIND6);
		}
	}
	if (cambiamento&(1<<PIND7))
	{
		if ((old&(1<<PIND7))==0)
		{
			pressed= (1<<PIND7);
		}
	}
	
}
