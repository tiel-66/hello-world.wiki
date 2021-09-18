## Die Fußzeile ist auf allen Seiten gleich.

`das ist die Überschrift des Codeblocks`
	
	int main(int argc, char* argv[])
	{
		vector<string>	arguments(argv + 1, argv + argc);
		SimpleTimer	tmr;

		{
			TestBlockingQueue();
			TestCallbackHandler();
		}

		tmr.PrintElapsedTime("Verstrichene Zeit");
		return 0;
	}
Hier gehts nach dem Codeblock weiter
