		string sIncomeValue = @"Internet - Free WiFi
		Entertainment - 32-inch flat-screen TV with satellite
		channels
		Food & Drink - Refrigerator, cofee/tea maker, room service, and microwave (on
		request)
		Sleep - Blackout drapes/curtains
		Bathroom - Private bathroom, shower/tub combination, free toiletries, and a hair
		dryer
		Practical - Phone, iron/ironing board, and desk;  rollaway/extra beds available
		on request
		Comfort - Air conditioning and daily housekeeping
		Need to Know - No cribs (infant beds) available
		Non-Smoking
		Connecting/adjoining rooms can be requested, subject to
		availability
		Full Breakfast, Free Parking, Free Wireless Internet.";

		Dictionary<string, string> dicHeadersAndText = new Dictionary<string, string>();
		try
		{
			string[] sLines = sIncomeValue.Split(new string[] { Environment.NewLine }, StringSplitOptions.None);
			List<string> arrLines = new List<string>();
			RegexOptions options = RegexOptions.None;
			Regex regex = new Regex("[ ]{2,}", options);
			for (int i = 0; i < sLines.Length; i++)
			{
				string sLine = sLines[i];
				sLine = regex.Replace(sLine, " ").Trim();
				if (sLine.Length == 0) continue;
				char sFChar = sLine[0];
				if (!Char.IsUpper(sFChar) && arrLines.Count > 0)
				{
					arrLines[arrLines.Count - 1] += " " + sLine;
					continue;
				}
				arrLines.Add(sLine);
			}
			string sHeader = "", sText = "", sSep = " - ", sOtherText = "";
			int iIndexSep = 0;
			foreach (string asLine in arrLines)
			{
				iIndexSep = asLine.IndexOf(sSep);
				if (iIndexSep > 0)
				{
					sHeader = asLine.Substring(0, iIndexSep).Trim();
					if (sHeader == "Other") sHeader = "Additionally";
					sText = asLine.Substring(iIndexSep + sSep.Length).Trim();
					dicHeadersAndText.Add(sHeader, sText + ".");
					continue;
				}
				if (sOtherText.Length == 0) sOtherText = asLine.Trim();
				else sOtherText = sOtherText + ". " + asLine.Trim();
			}
			if (sOtherText.Length > 0)
			{
				if (dicHeadersAndText.Count > 0) dicHeadersAndText.Add("Other", sOtherText);
				else
				{
					//log this situation when Headers zero and only Other exist
					//Attention: 
					//Header is zero
					//sIncomeValue to log
				}
			}
			//check
			//foreach (KeyValuePair<string,string> objKV in dicHeadersAndText)
			//{
			//	Console.WriteLine(objKV.Key);
			//	Console.WriteLine(objKV.Value);
			//}
		}
		catch (Exception exc)
		{
			//Alert: 
			//error to console to logg view to see exception
			//sIncome Value, exc.Message, exc.Stacktrace
		}
		if (dicHeadersAndText.Count == 0)
		{
			dicHeadersAndText.Add("", sIncomeValue);
		}
		// CONVERT to JSON[] room_description[]/header/text