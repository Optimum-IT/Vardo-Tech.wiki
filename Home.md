/*
===============================================================================================================================================================

Project: JPMorgan Chase 'Example Assignment - Super Simple Stock Market'

Author: Mickael S. Vardo (referred by Daniel McGuinness/Optimum IT)
Created: 2016-02-11

Copyright (c) 2016, Mickael S. Vardo. All rights reserved.

===============================================================================================================================================================

GENERAL REMARKS

-- Although eager to learn, I am definitely not an expert in trading/banking/finance, so I cannot be sure everything I do is right,
   e.g. when determining the price of a stock if there is no recorded trade (I took it to be par value since this is the initial price).
   Could use the last call to get_dividend_yield too (?).
-- I have no idea what the volume of trades per hour is, so I used a linked list to record them. But in other situations, a circular buffer could be better,
   depending on the frequency. Other possibilities could be envisioned too if I had a more precise definition of the context.
-- More importantly, I assumed the function "get_last_15_minutes_volume_weighted_price" was seldom called. If the opposite is true, for example if this
   volume weighted price is to be determined in real time several times per second, then it would make sense to optimize the function and not sweep
   over the past 15 minutes recorded trades every time. Instead, this could be easily optimized by keeping two counters in each stock class, one as an
   accumulator of price, increased with each new trade and decreased with trades older than 15 minutes, same reasoning for quantities.
   As I said, this is the type of decision I can make only if I have access to more information regarding the project (i.e. context).
-- This is a small project, less than 1000 lines so I put everything in the same file, including declarations and inline functions for convenience.
-- In general, I will NOT check for parameters integrity/errors, nor include memory errors controls here, because of the lack of context.
-- I do not know if it is a custom to store prices in pennies, just like the table in the spec, but I stored and displayed everything in pennies.
-- I assume this is NOT a multi-threading environment. So I do not lock/etc.
-- I assume stock symbols are ASCII characters, not Unicode and/or complicated multi-bytes encoding. Not sure if, say, Chinese exchange symbols are different.
-- Time taken for the task: about 4 hours, including tests.

===============================================================================================================================================================
*/

#define _CRT_SECURE_NO_WARNINGS // as a simplification here


// NOTE: we do not really need the following includes other than for test/debug purposes.
// NOTE: I will not use the textbook C++ console functions 'cout' etc. here, and no GUI is required anyway.
#include "stdio.h"
#include "conio.h"
#include "string.h"


// Some math functions used below
#include "math.h"



// Defines
#define EPSILON 0.00000001	// to prevent rounding errors
#define NULL_PTR 0			// null pointer


// helper for debug
void print_time( double time )
{
	// time display
	double milliseconds = time;
	double seconds = floor( milliseconds / 1000.0 );
	double minutes = floor( seconds / 60.0 );
	double hours = floor( minutes / 60.0 );
	double days = floor( hours / 24.0 );

	milliseconds -= seconds * 1000.0;
	seconds -= minutes * 60.0;
	minutes -= hours * 60.0;
	hours -= days * 24.0;

	// NOTE: not calculating the day of the year, for simplification
	printf( "time:%.3f (%.0fd %02.0fh %02.0fm %02.0fs %06.2fms)\n", time, days, hours, minutes, seconds, milliseconds );
	return;
}


//=============================================================================================================================================================
//
// Class: Trade
//
// Description: manage a trade.
// NOTE: I could also nest Trade class inside Stock one, but while half justified from an OOP point of view, it would not help reading or supporting this code.
//
//=============================================================================================================================================================
struct Trade
{
	enum
	{
		TYPE_BUY = 0,			// buying stock
		TYPE_SELL,				// selling stock
		TYPE_END_OF_ENUM
	};

	Trade* previous;			// two ways linked list (not using STL here)
	Trade* next;				// linked list

	double time;				// arbitrary initial date (1900-01-01 at 00:00) and one millisecond unit (double is 64-bit, this should cover any reasonable past and future history)
	int type;					// NOTE: I could save some space by using only a bit, same for time stamp, but my priority here is to make the code readable.
	double quantity_of_shares;	// quantity of shares
	double price;				// traded price in pennies


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// dump( )
	//
	// Description: output all data to the console, mainly for debug purposes.
	//
	void dump( )
	{
		printf( "Trade::this:%08X\n", this );
		printf( "previous:" );
		if( previous == NULL_PTR ) printf( "NULL_PTR\n" ); else printf( "%08X\n", previous );

		printf( "next:" );
		if( next == NULL_PTR ) printf( "NULL_PTR\n" ); else printf( "%08X\n", next );

		print_time( time );

		char* type_text[2] = { "TYPE_BUY", "TYPE_SELL" };
		if( (type >= 0) && (type < TYPE_END_OF_ENUM) ) printf( "type:%s (%d)\n", type_text[ type ], type );
		else printf( "type:!!!UNKNOWN (%d)!!!\n", type );

		printf( "quantity_of_shares:%.2f\n", quantity_of_shares ); // NOTE: should be an integer, but I still display it with a few decimals to be sure
		printf( "price:%.4f pennies\n", price );

		return;
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// Trade( double _time, int _type, double _quantity_of_shares, double _price )
	//
	// Description: constructor, initialize variables.
	// NOTE: input parameters are NOT checked for validity, I assume they are correct (undefined in the spec).
	//
	Trade( Trade* _previous, double _time, int _type, double _quantity_of_shares, double _price ) :
		previous( _previous ),
		next( NULL_PTR ),	// so as to indicate the end of list
		time( _time ),
		type( _type ),
		quantity_of_shares( _quantity_of_shares ),
		price( _price )
	{
		printf( "new Trade( _previous:%08X, _time:%f, _type:%d, _quantity_of_shares:%f, _price:%f )\n", _previous, _time, _type, _quantity_of_shares, _price );
		//
		return;
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// ~Trade( )
	//
	// Description: destructor.
	//
	~Trade( )
	{
		//
		return;
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
};



//=============================================================================================================================================================
//
// Class: Stock
//
// Description: contains variables associated with a stock, e.g. symbol, last dividend, etc. and manage them.
//
//=============================================================================================================================================================
struct Stock
{
	enum
	{
		TYPE_COMMON = 0,	// common stock
		TYPE_PREFERRED,		// preferred stock
		TYPE_END_OF_ENUM
	};

	// NOTE: some space could be saved by making a union or using inherited classes and getting rid of e.g. "fixed_dividend" for common stock
	// if it is unused but no memory contrainst was given in the specification and keeping the same structure for both common and preferred stocks
	// also allows switching from one type to another (no idea if this can happen in the real world though).

	int symbol_length;		// symbol's number of characters; not really used here but could be, depending on the user interface.
	char* symbol;			// symbol in 7-bit ASCII text string, null-terminated for convenience so actually takes symbol_length + 1 bytes in memory.
	int type;				// either TYPE_COMMON or TYPE_PREFERRED

	double par_value;		// par value in pennies
	double last_dividend;	// last dividend in pennies
	double fixed_dividend;	// fixed dividend ratio (NOT a percentage)

	Trade* first_trade;		// keep track of stock's trades history
	Trade* last_trade;		// NOTE: could also use STL for linked list but not mandatory here


	// NOTE: I implemented the functions inline (inside the class declaration) below for simplicity.

	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// get_dividend_yield( double price )
	//
	// Description: return the dividend yield, with a different calculation method depending on the stock type.
	//
	double get_dividend_yield( double price )
	{
		// NOTE: assume( abs( price ) > EPSILON ): the spec does not precise if price is always valid (i.e. non-null) or not.
		if( abs( price ) < EPSILON )
		{
			printf( "!!!WARNING!!! get_dividend_yield: abs( price ) < EPSILON. Behavior undefined.\n" );
			return 0.0; // !!!undefined!!!
		}
		if( type == TYPE_COMMON ) return last_dividend / price;
		// assume( type == TYPE_PREFERRED ): if type is unknown, type is preferred stock by default here.
		return (fixed_dividend * par_value) / price;
	};


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// get_PE_ratio( double price )
	//
	// Description: return the P/E ratio.
	// NOTE: the spec is unclear as to what dividend I should use here (formula reads "dividend" instead of "last dividend"),
	// but since it says the function only takes price as input, I will use the last dividend.
	//
	double get_PE_ratio( double price )
	{
		// assume( abs( last_dividend ) > EPSILON ): the spec does not precise if last_dividend can be null or not
		if( abs( last_dividend ) < EPSILON )
		{
			printf( "!!!WARNING!!! get_PE_ratio: abs( last_dividend ) < EPSILON. Behavior undefined.\n" );
			return 0.0; // !!!undefined!!!
		}
		return price / last_dividend;
	};


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// record_trade( double time, int type, int quantity_of_shares, double price )
	//
	// Description: add a trade to the stock's history.
	// Parameters: same as 'Trade' members.
	// NOTE: could return an error (if memory overflow, etc.)
	//
	void record_trade( double time, int type, double quantity_of_shares, double price )
	{
		// I assume input parameters are valid.
		// IMPORTANTLY, I assume time is continuous and only goes forward.
		// I also assume memory is sufficient and will not trigger an error/exception.
		Trade* new_trade = new Trade( last_trade, time, type, quantity_of_shares, price );

		// link existing list with new trade
		if( last_trade != NULL_PTR ) last_trade->next = new_trade;

		// update linked list trackers
		last_trade = new_trade;
		if( first_trade == NULL_PTR ) first_trade = new_trade;
		return;
	};
	

	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// get_last_15_minutes_volume_weighted_price( double current_time )
	//
	// Description: return volume weighted stock price for the past 15 minutes.
	// Parameters: current_time, just like Trade::time, has a 1-millisecond unit.
	// It counts from, say, 1900-01-01 00:00, which is not important here since we only use relative times.
	// NOTE: I assume this is NOT a multi-threading environment and will not lock and/or use critical sessions here.
	//
	double get_last_15_minutes_volume_weighted_price( double current_time )
	{
		// volume weighted price variables
		double price = 0.0;
		double quantity = 0.0;

		// sweep the list backwards until we exceed 15 minutes
		Trade* trade = last_trade;

		while( trade != NULL_PTR ) // break if beginning of list reached
		{
			if( (current_time - trade->time) >= 15 * 60 * 1000 ) break; // break if 15 minutes reached
			price += trade->price * trade->quantity_of_shares;
			quantity += trade->quantity_of_shares;
			trade = trade->previous;
		}

		if( abs( quantity ) < EPSILON ) return 0.0; // NOTE: the spec does not deal with this situation, so I assume quantity of zero returns zero and avoid division by zero.
		return price / quantity;
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// get_price( )
	//
	// Description: return stock's price.
	// NOTE: spec is mute regarding to where the prices come from. So I will use the last traded price or, if absent, the par value (no idea if that makes sense).
	//
	double get_price( )
	{
		if( last_trade == NULL_PTR ) return par_value;
		return last_trade->price;
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// dump( double current_time  )
	//
	// Description: output all data to the console, mainly for debug purposes.
	//
	void dump( double current_time )
	{
		printf( "Stock::this:%08X\n", this );
		printf( "symbol_length:%d\n", symbol_length );
		printf( "symbol:'%s'\n", symbol );

		char* type_text[2] = { "TYPE_COMMON", "TYPE_PREFERRED" };
		if( (type >= 0) && (type < TYPE_END_OF_ENUM) ) printf( "type:%s (%d)\n", type_text[ type ], type );
		else printf( "type:!!!UNKNOWN (%d)!!!\n", type );

		printf( "par_value:%.4f pennies\n", par_value );
		printf( "last_dividend:%.4f pennies\n", last_dividend );
		printf( "fixed_dividend:%.2f %%\n", fixed_dividend * 100.0 );

		printf( "get_dividend_yield( 100.0 ) returns %.4f\n", get_dividend_yield( 100.0 ) );
		printf( "get_PE_ratio( 100.0 ) returns %.4f\n", get_PE_ratio( 100.0 ) );
		printf( "get_price( ) returns %.4f pennies\n", get_price( ) );
		printf( "get_last_15_minutes_volume_weighted_price( time ) returns %.4f pennies\n", get_last_15_minutes_volume_weighted_price( current_time ) );

		printf( "first_trade:" );
		if( first_trade == NULL_PTR ) printf( "NULL_PTR\n" ); else printf( "%08X\n", first_trade );

		printf( "last_trade:" );
		if( last_trade == NULL_PTR ) printf( "NULL_PTR\n" ); else printf( "%08X\n", last_trade );

		if( last_trade != NULL_PTR )
		{
			for( Trade* trade = first_trade; trade != NULL_PTR; trade = trade->next )
			{
				printf( "_ _ _ _ _ _ _ _ _ _ _ _ _ _ _\n" );
				trade->dump();
			}
		}

		return;
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// Stock( char* _symbol, int _type, double _par_value, double _last_dividend, double _fixed_dividend )
	//
	// Description: constructor, initialize members.
	// Parameters: same as members.
	// NOTE: input parameters are assumed to be valid (they are NOT checked).
	//
	Stock( char* _symbol, int _type, double _par_value, double _last_dividend, double _fixed_dividend ) :
		type( _type ),
		par_value( _par_value ),
		last_dividend( _last_dividend ),
		fixed_dividend( _fixed_dividend ),
		first_trade( NULL_PTR ), // no history yet
		last_trade( NULL_PTR ) //
	{
		printf( "new Stock( _symbol:%08X, _type:%d, _par_value:%f, _last_dividend:%f, _fixed_dividend:%f )\n", _symbol, _type, _par_value, _last_dividend, _fixed_dividend );

		// determine symbol string length and allocate memory
		symbol_length = strlen( _symbol );			// strlen is deprecated and not secure, but will do here
		symbol = new char[ symbol_length + 1 ];		// reserve space for final null character
		// assume no memory error

		// copy symbol name
		strcpy( symbol, _symbol );

		return;
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// ~Stock( )
	//
	// Description: destructor, free memory.
	//
	~Stock( )
	{
		// deleting all trades
		Trade* trade = first_trade;

		while( trade != NULL_PTR )
		{
			Trade* next_trade = trade->next;
			delete trade;
			trade = next_trade;
		}

		// free other memory allocation
		delete [ ] symbol;

		return;
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
};




//=============================================================================================================================================================
//
// Class: GBCE_Stocks
//
// Description: holder for all GBCE stocks.
//
//=============================================================================================================================================================
struct GBCE_Stocks
{
	Stock** stocks;
	int number_of_stocks;

	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// get_all_share_index( )
	//
	// Description: calculate GBCE all share index using geometric mean.
	// NOTE: spec is mute regarding to where the prices come from. So I will use the last traded price or, if absent, the par value (no idea if that makes sense).
	//
	double get_all_share_index( )
	{
		// assume( number_of_stocks > 0 )
		if( number_of_stocks == 0 )
		{
			printf( "!!!WARNING!!! get_all_share_index: number_of_stocks == 0. Behavior undefined.\n" );
			return 0.0;
		}

		double p = 1.0;
		for( int i = 0; i < number_of_stocks; i++ ) p *= stocks[ i ]->get_price( );
		return pow( p, 1.0 / double( number_of_stocks ) );
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// dump( double current_time )
	//
	// Description: output all data to the console, mainly for debug purposes.
	//
	void dump( double current_time )
	{
		printf( "GBCE_Stocks::this:%08X\n", this );
		printf( "stocks:%08X\n", stocks );
		printf( "number_of_stocks:%d\n", number_of_stocks );
		printf( "get_all_share_index( ) returns %.4f\n", get_all_share_index( ) );
		
		for( int i = 0; i < number_of_stocks; i++ )
		{
			printf( "_____________________________________________\n" );
			printf( "stocks[ %d ]:%08X\n", i, stocks[ i ] );
			stocks[ i ]->dump( current_time );
		}

		return;
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// GBCE_Stocks( int _number_of_stocks, Stock** _stocks )
	//
	// Description: constructor, initialize variables.
	// Parameters: each Stock is created BEFORE calling this function. I have no idea if stocks are to be added/removed later so I kept it simple.
	//
	GBCE_Stocks( int _number_of_stocks, Stock** _stocks ) :
		number_of_stocks( _number_of_stocks )
	{
		printf( "new GBCE_Stocks( _number_of_stocks:%d, _stocks:%08X )\n", _number_of_stocks, _stocks );

		// I assume no memory error/exception
		if( _number_of_stocks < 1 )
		{
			number_of_stocks = 0;
			stocks = NULL_PTR;
			return;
		}

		stocks = new Stock*[ _number_of_stocks ];
		for( int i = 0; i < _number_of_stocks; i++ ) stocks[ i ] = _stocks[ i ];

		return;
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
	// ~GBCE_Stocks( )
	//
	// Description: destructor, free memory.
	// NOTE: the array pointing to the stocks is destroyed, but not the Stock structures themselves.
	//
	~GBCE_Stocks( )
	{
		if( stocks != NULL_PTR ) delete [ ] stocks;
		return;
	}


	//---------------------------------------------------------------------------------------------------------------------------------------------------------
};



//=============================================================================================================================================================
//
// MAIN PROGRAM ENTRY POINT
//
//=============================================================================================================================================================
int main( )
{
	printf
	(
		"JPMorgan Chase 'Example Assignment - Super Simple Stock Market'\n"
		"Copyright (c) 2016, Mickael S. Vardo. All rights reserved.\n"
		"\n"
	);

	printf( "Create stocks...\n" );

	// Stock( char* _symbol, int _type, double _par_value, double _last_dividend, double _fixed_dividend )
	Stock stock_TEA( "TEA", Stock::TYPE_COMMON,      100,    0,    0    );
	Stock stock_POP( "POP", Stock::TYPE_COMMON,      100,    8,    0    );
	Stock stock_ALE( "ALE", Stock::TYPE_COMMON,       60,   23,    0    );
	Stock stock_GIN( "GIN", Stock::TYPE_PREFERRED,   100,    8,    0.02 );
	Stock stock_JOE( "JOE", Stock::TYPE_COMMON,      250,   13,    0    );

	Stock* stock_list[ 5 ] = { &stock_TEA, &stock_POP, &stock_ALE, &stock_GIN, &stock_JOE };

	printf( "Create portfolio...\n" );
	GBCE_Stocks portfolio( 5, stock_list );

	printf( "Record trades...\n" );
	double time = (((77.0 * 24.0 + 3.0) * 60.0 + 22.0) * 60.0 + 1.0) * 1000.0 + 123.45;

	// record_trade( double time, int type, int quantity_of_shares, double price )
	stock_TEA.record_trade( time, Trade::TYPE_BUY, 10, 200 );

	// advance time (1 second)
	time += 1000.0;
	stock_TEA.record_trade( time, Trade::TYPE_SELL, 10, 120 );

	// advance time (15 minutes)
	time += 15.0 * 60.0 * 1000.0;
	stock_TEA.record_trade( time, Trade::TYPE_SELL, 0, 20 );

	// advance time (1 second)
	time += 1.0 * 1000.0;
	stock_TEA.record_trade( time, Trade::TYPE_BUY, 19, 49 );

	// advance time (1 second)
	time += 1.0 * 1000.0;
	print_time( time );

	printf( "Display current state...\n" );
	portfolio.dump( time );

	printf( "Press any key to exit..." );
	_getch( );
	return 0;
}




//=============================================================================================================================================================
// EOF
