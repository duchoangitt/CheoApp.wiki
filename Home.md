Chéo App

//Import

maven { url 'https://jitpack.io' }

implementation 'com.github.duchoangitt:CheoApp:1.0.3'


//In Splash

EzAdDialog.loadJson(this);

//In OnBackPress
 new EzAdDialog(this) {
            @Override
            public void onAction(Action action, String apId) {
                if(action!=Action.SHOW)finish();
            }

}.showDialog();

