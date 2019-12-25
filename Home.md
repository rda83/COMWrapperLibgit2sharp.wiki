&НаКлиенте
Процедура Команда1(Команда)
	
	//Коммиты();
	//КоммитыПоВеткам();
	КоммитыПоПути();	
КонецПроцедуры

#Область Примеры

&НаКлиенте
Процедура Ветки()

	GIT = ОбъектGit();
	
	ветка = GIT.Checkout("br1");
	Сообщить(ветка.CanonicalName());
	Сообщить("_____");
	
	Branches = GIT.GetBranches();
	
	Для каждого Элемент Из Branches Цикл
	
		
		Сообщить(Элемент.CanonicalName());
	КонецЦикла; 

КонецПроцедуры

&НаКлиенте
Процедура Коммиты()

	GIT = ОбъектGit();
	Commits = GIT.GetCommits();
	
	Для каждого Элемент Из Commits Цикл
	
		
		Сообщить(Элемент.MessageShort());
	КонецЦикла;
	
КонецПроцедуры

&НаКлиенте
Процедура КоммитыПоВеткам()

	GIT = ОбъектGit();
	Ветка1 = GIT.GetBranch("master");
	Ветка2 = GIT.GetBranch("br1");

	Commits = GIT.GetCommits(Ветка1, Ветка2);
	
	Для каждого Элемент Из Commits Цикл
	
		Сообщить(Элемент.MessageShort());
	КонецЦикла;
КонецПроцедуры

&НаКлиенте
Процедура КоммитыПоПути()

	GIT = ОбъектGit();
		
	Commits = GIT.GetCommitsByPath("C:\reps\demoArchiveRemote.git\obj1\objectFile1");
	Для каждого Элемент Из Commits Цикл
	
		Сообщить(Элемент.MessageShort());
	КонецЦикла;
	
КонецПроцедуры

&НаКлиенте
Функция ОбъектGit()

	GIT = новый COMОбъект("GitRepository");
	GIT.OpenRepository("c:\reps\demoArchiveRemote.git\");
	
	Возврат GIT;
КонецФункции

#КонецОбласти
