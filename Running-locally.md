### 1. Prerequisites
- [Git](https://git-scm.com/)
- [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) with UWP Development Kit

### 2. Clone neccessary repos
Clone the repos of UniversalSoundboard and davClassLibrary, ideally in the same directory.

```
git clone https://github.com/dav-apps/UniversalSoundboard
git clone https://github.com/dav-apps/davClassLibrary
```

davClassLibrary is the package responsible for data storage and sync functionality. If you cloned davClassLibrary to another directory, you need to add the project to the solution manually.

### 3. Open the project in Visual Studio
Open the solution file of UniversalSoundboard in Visual Studio.
The file is named `UniversalSoundBoard.sln` and is located in the UniversalSoundboard directory.

### 4. Add Env.cs
Add the file `Env.cs` in the `Strings` folder of the main UniversalSoundBoard project with the following content:

```
namespace UniversalSoundboard
{
    public class Env
    {
        public static string DavApiKeyDev = "";
        public static string DavApiKeyProd = "";
        public static string AppCenterSecretKey = "";
        public static string YoutubeApiKey = "";
    }
}
```

This file contains all API keys, which are used for specific functionality within the app, but are not necessary for running the app. If you have any API keys, you can specify them here. If you leave these values empty, some functionality like login and YouTube playlist downloads will not work.

### 5. Run the project
To run the project, select the packaging project and run it in x64 Debug mode.

![Run configuration](https://am3pap001files.storage.live.com/y4mqEtqWDltxWEBgu4ROypVC4_vy3EOvtliTN3c3arEr6x6f7EmCDnOSfIZuOCnF9LU7FDZHysJ9LYkSXbwrJOvHNhXIlN1-4RGpVFRtFPqV9VkzzeFZjI4eBy5eCPEP-AejKZ4wHyacPOGI09q2e7xaPqlCUvCLJo951Bj-U8mbJduPmK6io8MUcsyQiLtTcZb?width=552&height=191&cropmode=none)

If there are still any errors, you might need to rebuild the solution multiple times or restart Visual Studio.