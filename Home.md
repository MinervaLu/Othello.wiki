Welcome to the Othello wiki!
ArrayList<Disk> valid=new ArrayList<Disk>();
    	valid=b.validMove(color);
    	Disk move=new Disk(0,0,1);
        if(valid.contains(move)){
        jButton1.setForeground(new java.awt.Color(51, 255, 51));
        jButton1.setText("O");
        color=-color;
        b.add(move);
        b.update(move);
        valid=b.validMove(color);
        for (int i=0;i<valid.size();i++){
        	Disk disk=valid.get(i);
        	int row=disk.row;
        	int col=disk.col;
        	but[row][col].setText("Valid");
        }
        }
        else{
        	System.out.println("invalid");
        	JOptionPane pane = new JOptionPane("It's an invalid move");
        	pane.showMessageDialog(null,"Invalid move, try a different location");
        }