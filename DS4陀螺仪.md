如果要在Pro手柄/Joycons中使用DS4陀螺仪（用于PS Now或PS Remote），那么你来对地方了

希望您也是一名开发人员...

1. 构建此存储库，但首先，您需要构建[ViGEm.NET](https://github.com/Davidobot/ViGEm.NET)，因为我为陀螺仪使用了特殊版本。 编译它，并通过NuGET作为本地源安装编译后的软件包。
2. 编译[ViGEmBus](https://github.com/Davidobot/ViGEmBus)（此版本使用.inf更加容易），但是请确保将[ViGEmClient](https://github.com/Davidobot/ViGEmClient)软链接/复制到名为`client`的文件夹中，因为它们共享一些头文件。
3. 在尝试安装驱动程序之前，将Windows设置为`bcdedit /set testsigning on`（因为我们没有正确地对驱动程序进行签名）
4. 正确[签名驱动程序](https://docs.microsoft.com/en-us/windows-hardware/drivers/develop/signing-a-driver-during-development-and-testing)并安装
   `.\devcon.exe install "C:\Users\<user>\source\repos\ViGEmBus\bin\x64\ViGEmBus\ViGEmBus.inf" Root\ViGEmBus (实例)`
5. 运行BetterJoy并享受您的陀螺仪:)