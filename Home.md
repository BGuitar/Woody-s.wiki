#!/usr/bin/env python3
# has new public key method, transparent to user.

from tkinter import *
import sys
import random
import math


global seedE2

def EncryptKey(hypot):
    #print('hypot',hypot)
    ang2 = math.sin(hypot/1000)
  
    return(int(ang2*(10**16)))

def DecryptKey(seed):
    #print('seed',seed)
    numd = seed/10**16
    #print('numd',numd)
    nangd=math.asin(numd)
    #print('nangd',nangd)
    iangd=round(nangd,3)
    #print('seed',int(iangd*1000))
    return(int(iangd*1000))

def EncryptData():
    global seedE2
    
    emsg=encryptwin.ftext.get('1.0',END)
    
    
    if(emsg=='\n'):     #no msg to encrypt
        return

    ln=len(emsg)
    while(emsg[ln-1] == '\n'):
        emsg = emsg[:-1]  # cut CR on end
        ln -= 1
        if(flag==True):
            print('cut')
    msg=emsg
    
    
    seedE=random.randint(128,299)

    random.seed(seedE)

    
    lst=['']*len(msg)
    for x in range(0,len(msg)):
        nkey=random.randint(128,299)
        if(flag==True):
            print(ord(msg[x]))
        if(ord(msg[x])==10):
            ang = math.sin(31/nkey)   # dummy 31 for CR 
            
        else:
            ang = math.sin(ord(msg[x])/nkey)        
        lst[x]=int(ang*(10**16))
    if(flag==True):
        print('enc lst',lst,'\n')
    sv=''
    llen=len(lst)
    for x in range(0,llen):
        sv += str(lst[x])
#-----------Encrypt Key------------------
   
    seedE2=EncryptKey(seedE)
    sv += str(seedE2)
    #exit()
    if(flag == True):
        print("Data List=",lst,'\n')
        print("Saved Msg =",sv,'\n','leng=',len(sv))
        print("initkey=",seedE)
    

    encryptwin.label1.grid_remove()   # hide label
    pnText=StringVar()
    pnText.set(str(seedE2))
    #encryptwin.pnentry.configure(textvariable=pnText) # put PN in entry
    #encryptwin.pnentry.grid(row=2,column=1) #show entry
    encryptwin.labelpk.grid(row=2,column=1)
    filename = encryptwin.entry1.get()  #get file name
    filename += '.txt'

    with open(filename, 'w')as savf:  # save it
        y=savf.write(sv)
 
def warn():
    decryptwin.label1.grid_remove()
    decryptwin.btn04.grid(row=2,column=1)

def clearWarn():    
    decryptwin.btn04.grid_remove()
    decryptwin.label1.grid(row=2,column=1)   
    
        
def DecryptData():
    
    
    decryptwin.ftext.delete('1.0',END)
    
    #public = int(decryptwin.entry1.get())
    enfile = decryptwin.entry1.get()
    #print(enfile)
    enfile += '.txt'
    try:
        with open(enfile, 'r')as myfile:  #read it
            sv2 = myfile.read()
    except:
        warn()
        

    iangd = DecryptKey(int(sv2[-16:]))#get key
    sv2 = sv2[:-16]     # cut key
    llngth = len(sv2)
    while(sv2[llngth-1] == '\n'):
        sv2 = sv2[:-1]  # cut CR on end
        llngth -= 1
        if(flag==True):
            print('cut')
    
    newln=len(sv2)
    if(flag==True):
        print('ln',newln,sv2)
    

    if(flag==True):
        print('by 16',newln//16)

    nlst=['']*(newln//16)
    
    y=0
    for x in range(0,newln,16):
        nlst[y] = sv2[x:x+16]
        if(flag==True):
            print('nlst[',y,'] =',nlst[y])
        y += 1
    if(flag == True):
        print(nlst)
    

    if(flag==True):
        print('Decoded Seed=',iangd)

    random.seed(iangd)

    nmsg=''
    for x in range(0,len(nlst)):
        nkey=random.randint(128,299)
    
        num = int(nlst[x])/10**16
        nang=math.asin(num)
        iang=round((nang*nkey),0)
        iang = int(iang)
        if(iang==31):      # CR dummy
            nmsg += '\n'
        else:
            nmsg += chr(iang)
    print("\nMsg Decoded=",nmsg)
    decryptwin.ftext.insert('1.0',nmsg)





def exit():
    encryptwin.destroy()
    encryptwin.ftext.destroy()
    decryptwin.destroy()
    decryptwin.ftext.destroy()
    sys.exit('')

def dectop():
    global seedE2

    encryptwin.ftext.grid_remove()
    encryptwin.grid_remove()
    decryptwin.grid(row=0,column=0)
    decryptwin.ftext.grid(row=3,column=0)
    if(seedE2 != ''): #  encrpt was done
        
        Text = StringVar()  #Type it
        #pkstr=encryptwin.pnentry.get()   
        ##Text.set(pkstr)
        #decryptwin.entry1.configure(textvariable=Text) # put public key in decryptwin
        fstr= encryptwin.entry1.get()                  # get file name
        nText=StringVar()
        nText.set(fstr)        # put it in decrpt win
        decryptwin.entry1.configure(textvariable=nText)

def enctop():
    decryptwin.ftext.grid_remove()
    decryptwin.grid_remove()
    encryptwin.grid(row=0,column=0)
    encryptwin.ftext.grid(row=3,column=0)

def cleard():
    decryptwin.ftext.delete('1.0',END) #clear dec win
    nText=StringVar()
    nText.set('noname')  
    decryptwin.entry1.configure(textvariable=nText)

def clear():
    

    
    encryptwin.ftext.delete('1.0',END) #clear enc win
    decryptwin.ftext.delete('1.0',END) #clear dec win
    #encryptwin.pnentry.grid_remove()  # hide PN entry
    encryptwin.labelpk.grid_remove()  # hide label
    encryptwin.label1.grid(row=2,column=1) # show label
    nText=StringVar()
    nText.set('noname')  
    encryptwin.entry1.configure(textvariable=nText)
    decryptwin.entry1.configure(textvariable=nText)
    #Text=StringVar()
    #Text.set('0000000000000000')  
    #encryptwin.pnentry.configure(textvariable=Text)
    #decryptwin.entry1.configure(textvariable=Text)
    print('screen cleared')

class Crypto(Frame): #Encrypt window
    
    
    def __init__(self,master=None):
        Frame.__init__(self,master,bg="white")
  
        self.Init_Val  = StringVar()
        self.Init_Val.set('0')
        

        self.grid()
        self.createWidgets()


    def createWidgets(self):
#-----------------------------------------Encrypt Win Name ---------------------------------
        self.labelWN = Label(self,text='Encrypt Window',font=('helevitca','14','bold'),fg='black',bg='#ddd',relief='ridge',bd=3)
        self.labelWN.grid(row=0,column=0)
#-----------------------------------Go to Decrypt Win Button-----------------------------------
        self.btn01 = Button(self,text='To Decrypt-Win',bg='#ddd',fg='black',font=('helevitca','10'),relief='raised',bd=3,command=lambda:dectop())
        self.btn01.grid(row=0,column=1)
#----------------------------------Encrypt Button-----------------------------------------
        self.btn02 = Button(self,text='Encrypt Your Msg',font=('helevitca','12'),bg="yellow",fg='black',relief='raised',bd=3,command=lambda:EncryptData())
        self.btn02.grid(row=0,column=2)
#----------------------------------Enter Msg Label-----------------------------------------
        self.label1 = Label(self,text='VV Enter Your Msg Below VV',font=('helevitca','14'),bg="#fff")
        self.label1.grid(row=2,column=1)
#------------------------------------------------Encrypted Public Key------------------------------------
        #pnText= StringVar()
        #pnText.set('0000000000000000')
        #self.pnentry = Entry(self,textvariable=pnText,fg="black",bg='#ddd',font=("Helvetica",12,'bold'),justify='center')
        #self.pnentry.grid(row=1,column=1)
#----------------------------------Pub Numb label-----------------------------------------
        self.labelpk = Label(self,text='*****Message Encrypted*****',font=('helevitca','14'),bg="#fff",fg="red")
        self.labelpk.grid(row=2,column=1)
#----------------------------------Clear Button-----------------------------------------
        self.btn03 = Button(self,text='Clear',font=('helevitca','12'),bg="#ddd",fg='black',relief='raised',bd=3,command=lambda:clear())
        self.btn03.grid(row=2,column=0)
#----------------------------------Exit Button-----------------------------------------
        self.btn03 = Button(self,text='Exit',font=('helevitca','12'),bg="red",fg='black',relief='raised',bd=3,command=lambda:exit())
        self.btn03.grid(row=2,column=2)
#----------------------------------Entry Filename-----------------------------------------
        self.label2 = Label(self,text='Encrypted File to Save-->',font=('helevitca','12'),bg="#fff")
        self.label2.grid(row=1,column=0)
#--------------------------File Name Entry -----------------
        patText = StringVar()  #Type it
        patText.set('noname')
        self.entry1=Entry(self,textvariable=patText,fg="black",bg='#ddd',font=("Helvetica",12,'bold'),justify='center')
        self.entry1.grid(row=1,column=1)
#----------------------------------Entry Filename-----------------------------------------
        self.label3 = Label(self,text='.txt',width=6,font=('helevitca','12'),bg="#ccc",justify='left')
        self.label3.grid(row=1,column=2)
#------------------------------------------Text win------------------------------------------------
        self.ftext = Text(font=("Helvetica",14,'bold'),width=65,height=20)
        self.ftext.grid(row=3,column=0)
        self.ftext.focus_set()

#------------------------------------------------------

def main(argv):
    global flag

    flag=agrv[0]
    if(flag=='1'):
        flag=True
    else:
        flag=False
    


if __name__ == "__main__":
    global flag
    flag=False
    #print(sys.argv)
    ln = len(sys.argv)
    if(ln==2):
        if(sys.argv[1]=='1'):
            flag=True

    #print(flag)
        

#constant = 64
seedE2=''
root=Tk()
root.title("Woody's Dark Net Encrypt/Decrypt")
decryptwin=Crypto(root)
decryptwin.labelWN.configure(text='Decrypt Window')
decryptwin.btn01.configure(text='To Encrypt-Win',command=lambda:enctop())
decryptwin.btn02.configure(text='Decrypt Your Msg',command=lambda:DecryptData())
decryptwin.label1.configure(text='VV Decrypted Msg Below VV')
decryptwin.label2.configure(text='Encrypted File to Load-->')
decryptwin.btn04=Button(text='File Not Found.....Click Me',fg='red',font=('helevitca','14'),bg="#ccc",justify='left',command=lambda:clearWarn())
decryptwin.btn04.grid(row=2,column=1)
decryptwin.btn04.grid_remove()
decryptwin.labelpk.grid_remove()

decryptwin.ftext.grid_remove()
decryptwin.grid_remove()
encryptwin=Crypto(root)
#encryptwin.pnentry.grid_remove()
encryptwin.labelpk.grid_remove()

root.mainloop()


